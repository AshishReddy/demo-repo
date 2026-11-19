# Upgrading Single-Node OpenShift (SNO) from 4.19 to 4.20

To upgrade a **Single-Node OpenShift (SNO)** cluster from **4.19** to **4.20** (which uses Kubernetes 1.33 and is an Extended Update Support release), you must acknowledge the `admissionregistration.k8s.io/v1beta1` API removal, switch your update channel to `stable-4.20` (or `eus-4.20`), and trigger the update. Because this is a single-node deployment, your node will reboot during the process, causing brief downtime for both the control plane and running workloads.

---

## 1. Pre-Upgrade Checks & Backup

Before modifying the cluster, ensure it is healthy and you have a recovery point.

* **Verify cluster health:** Confirm all Cluster Operators are `Available=True`, `Progressing=False`, and `Degraded=False`, and verify the node is `Ready`.
  * **Why it's needed:** If an operator is degraded or a Machine Config Pool is stuck before an upgrade begins, the Cluster Version Operator (CVO) will either block the update or leave the node in a broken state mid-rollout.
  ```bash
  oc get co
  oc get nodes
  ```
* **Check for deprecated API alerts and usage:** Verify that no active workloads are calling removed APIs.
  * **Why it's needed:** OpenShift tracks calls to deprecated APIs via `apirequestcounts`. Identifying legacy controllers or webhooks before upgrading prevents silent failures once the API server stops serving those endpoints.
  ```bash
  oc get apirequestcounts -o custom-columns='RESOURCE:.metadata.name,REMOVEDIN:.status.removedInRelease,REQUESTCOUNT:.status.requestCount' | grep -v "<none>"
  ```
* **Check the upgrade path:** Verify that your current `4.19.z` patch version has a supported direct upgrade path to `4.20` using the [Red Hat OpenShift Update Graph](https://redhat.com "Red Hat OpenShift Update Graph").
  * **Why it's needed:** Jumping across unsupported patch builds can cause failed schema migrations or incompatible operator states.
* **Back up etcd:** Take an etcd snapshot on your SNO host before starting.
  * **Why it's needed:** On an SNO cluster, there is no quorum fallback if the single control-plane node fails to boot into the new Red Hat Enterprise Linux CoreOS (RHCOS) ostree deployment. An etcd snapshot plus static pod manifests is your only guaranteed way to restore cluster state without rebuilding from scratch.
  ```bash
  sudo /usr/local/bin/cluster-backup.sh /home/core/assets/backup
  ```
* **Plan for downtime:** Unlike multi-node clusters that drain workloads across nodes, an SNO node cannot reschedule pods elsewhere and will experience a full reboot during the OS update.

---

## 2. Acknowledge Removed APIs

OpenShift 4.20 removes the `admissionregistration.k8s.io/v1beta1` API (`mutatingwebhookconfigurations` and `validatingwebhookconfigurations`), which was inadvertently reintroduced in 4.17 and permanently removed in 4.20. The Cluster Version Operator blocks upgrades to 4.20 until you manually acknowledge this change.

* **Audit your workloads:** Ensure none of your custom manifests, admission webhooks, third-party operators, or CI/CD pipelines rely on `admissionregistration.k8s.io/v1beta1` (migrate them to `admissionregistration.k8s.io/v1`).
  * **Why it's needed:** If an admission webhook controller uses the removed `v1beta1` endpoint, it will fail to register or validate pods after the upgrade, potentially blocking new pod creation across the cluster.
* **Patch the `admin-acks` ConfigMap:** Run the following command as `cluster-admin` to clear the upgrade blocker:
  * **Why it's needed:** OpenShift intentionally halts minor-version upgrades behind an `AdminAckRequired` gate so an administrator explicitly takes responsibility for verifying workload compatibility with Kubernetes API removals.
  ```bash
  oc -n openshift-config patch cm admin-acks \
    --patch '{"data":{"ack-4.19-admissionregistration-v1beta1-api-removals-in-4.20":"true"}}' \
    --type=merge
  ```
* **Confirm the blocker is cleared:** Wait a minute and check the cluster upgrade status to verify that `Upgradeable` is no longer reporting `False` due to `AdminAckRequired`.
  * **Why it's needed:** Ensures the CVO has reconciled the ConfigMap update and unlocked the target 4.20 release edges.
  ```bash
  oc adm upgrade
  ```

---

## 3. Switch Channel and Trigger Upgrade

Once the cluster is ready, switch to the 4.20 channel and start the update. You can do this via the CLI or the Web Console (**Administration > Cluster Settings**).

* **Change the update channel:** Set your cluster to track the 4.20 stable stream (or `eus-4.20` if you plan to stay on Extended Update Support releases):
  * **Why it's needed:** OpenShift channels control which target release graph the CVO evaluates; staying on `stable-4.19` will only offer `4.19.z` errata patches and will never expose `4.20` minor updates.
  ```bash
  oc adm upgrade channel stable-4.20
  ```
* **Check available target versions:** List the recommended `4.20.z` versions available for your current build:
  * **Why it's needed:** Confirms that the OpenShift Update Service (OSUS) recognizes a clean, tested upgrade edge from your exact `4.19.z` build to `4.20.z`.
  ```bash
  oc adm upgrade
  ```
* **Start the upgrade:** Upgrade to the latest recommended `4.20` release (or replace `--to-latest` with a specific target like `--to=4.20.x`):
  * **Why it's needed:** Instructs the CVO to pull the 4.20 release payload and begin sequentially reconciling core cluster operators and machine configs.
  ```bash
  oc adm upgrade --to-latest
  ```

---

## 4. Monitor and Verify

The Cluster Version Operator will update control plane components first, followed by the Machine Config Operator applying the new RHCOS image (rebased on RHEL 9.6 in 4.20) and rebooting your single node.

* **Watch cluster progress:** Monitor the rollout from your terminal until `VERSION` displays `4.20.x` and `AVAILABLE` is `True`:
  * **Why it's needed:** Tracks individual operator rollouts (`PROGRESSING` changing from `True` to `False`) so you can spot any stuck operator early.
  ```bash
  watch -n 5 'oc get clusterversion; echo "---"; oc get nodes; echo "---"; oc get co'
  ```
* **Expect temporary API disconnection:** When the node reboots into the updated RHCOS image, `oc` commands will temporarily time out for several minutes until the kubelet and control plane pods restart.
  * **Why it's needed:** Unlike multi-node clusters where two API servers stay online while one reboots, SNO hosts a single `kube-apiserver` static pod, making brief API unavailability normal during the OS pivot.
* **Verify post-upgrade health and update installed operators:** Once the node returns and `oc get clusterversion` shows `4.20.x` completed, check **Operators > Installed Operators** in the Web Console to update any OLM operators (such as LVM Storage, Local Storage, or ODF) to their `4.20` channels.
  * **Why it's needed:** Add-on OLM operators do not automatically jump minor channels during a platform upgrade; updating them ensures ongoing security patches and full compatibility with Kubernetes 1.33.
