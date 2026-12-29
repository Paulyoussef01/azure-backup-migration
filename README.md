# Azure Migration, Backup and Disaster Recovery

Moving a small company from an old office server to Azure, then proving that its data can be
recovered from a deleted file, a lost server and a failed datacenter zone.

I tested every recovery and compared file fingerprints (SHA-256) before and after.

> Hands-on portfolio project after earning **AZ-900**, **AZ-104** and **SC-900**.
> Cedar Logistics is an invented company, and all servers and files are sample data.

## Overview

```mermaid
flowchart LR
    office["Office server<br/>(simulated on my PC)"]

    subgraph region["Azure, Sweden Central"]
        share["Azure Files<br/>company-files + snapshot"]
        vault["Recovery Services vault<br/>rsv-cedar"]
        subgraph z1["Zone 1"]
            vm["vm-files01"]
        end
        subgraph z2["Zone 2"]
            test["vm-files01-test<br/>isolated network"]
        end
    end

    office -- "AzCopy over HTTPS" --> share
    vm -- "Azure Backup" --> vault
    vm -- "Site Recovery: continuous copy" --> test
```

## Results

| Test | Result |
|---|---|
| Copy the office files to Azure | 8 files and 3 folders, **0 failures** |
| Recover a deleted invoice from a share snapshot | **Identical file** |
| Rebuild a server from backup | Running about 2 minutes after the restore started, **identical file** |
| Fail over to another zone (test failover) | **2 min 45 s**, **identical file** |
| Data that could be lost if zone 1 failed (RPO) | About **90 seconds**, as measured by Site Recovery |

## 1. Assess the servers

I imported five servers from a [CSV file](assessment/cedar-servers.csv) into Azure Migrate, which the
portal now calls Azure Catalyst.

- **Readiness:** 4 servers are ready. The fifth runs Windows Server 2012 R2, which is out of support,
  so it should be upgraded or replaced rather than only moved.
- **Right-sizing:** `cedar-app01` has 8 cores but uses 5% of them. Azure recommended 2 cores and 8 GB.
- **Cost:** the first estimate was **$771.68** a month. It assumed that the company already owned its
  Windows licences. With the settings corrected, it was **$1,176.42**.

| Part of the estimate | First | Corrected |
|---|---|---|
| Compute | $542.38 | $1,021.51 |
| Storage | $154.91 | $154.91 |
| Security (Defender for Cloud) | $74.40 | $0 |
| **Total per month** | **$771.68** | **$1,176.42** |

![Corrected monthly estimate](docs/02-estimate-corrected.png)

<details>
<summary>More screenshots: first estimate and server recommendations</summary>

![First estimate](docs/01-estimate-before.png)

These recommendations come from the first estimate, so the licence cost still shows 0.

![Recommended VM sizes](docs/03-server-recommendations.png)

</details>

## 2. Move the files

I copied the files to an Azure Files share with AzCopy. It used a short-lived SAS token, limited to
file storage and HTTPS, with no Delete permission.

![AzCopy result](docs/04-azcopy-copy.png)

Then I took a snapshot, deleted one invoice and restored it.

**Deleted**

![Invoice 002 is missing](docs/05-invoice-deleted.png)

**Restored from the snapshot**

![Invoice 002 is back](docs/06-invoice-restored.png)

## 3. Back up and restore a VM

`vm-files01` is a small Ubuntu VM with no open inbound ports. I managed it with Run Command instead
of SSH.

1. Created `contract.txt` and saved its fingerprint.
2. Backed up the VM to a Recovery Services vault.
3. Deleted the file.
4. Restored the backup as a new VM and checked the file there.

**Before the backup**

![Fingerprint before the backup](docs/07-backup-file-before.png)

**On the restored VM: the same fingerprint**

![Fingerprint on the restored VM](docs/09-backup-file-restored.png)

For a single file, **File Recovery** would be the normal choice. I restored the whole VM to test the
worst case, a lost server.

<details>
<summary>More screenshots: the file after deletion</summary>

![Empty folder](docs/08-backup-file-deleted.png)

</details>

## 4. Survive a zone failure

Azure Site Recovery kept a copy of the VM's disk in another availability zone. The test failover ran
on a separate network, so the original VM kept working.

![Protected, with an RPO of 1 minute](docs/11-dr-protected-rpo.png)

**The first test failed, even though Azure showed the VM as Healthy and Protected.** Zone 2 had no
capacity for that VM size. A second size failed for the same reason, and the third one worked.

![All Site Recovery jobs](docs/12-dr-all-jobs.png)

**The recovered VM running in zone 2**

![VM in zone 2](docs/13-dr-vm-in-zone2.png)

**The same file, with the same fingerprint**

![Fingerprint in zone 2](docs/14-dr-file-zone2.png)

<details>
<summary>More evidence: the original file in zone 1, and the job results as text</summary>

![Fingerprint in zone 1](docs/10-dr-file-zone1.png)

[Test failover jobs exported from Azure](docs/dr-test-evidence.txt)

</details>

## Backup or disaster recovery?

| | Backup | Disaster recovery |
|---|---|---|
| **Protects against** | Deleted files, mistakes, ransomware | A failed server, zone or region |
| **How** | Copies made on a schedule | A copy that is updated all the time |
| **Can go back** | As far as the oldest backup kept | 24 hours in this setup |

A company needs both. A deleted file is also deleted in the replicated copy, and a backup alone takes
longer to turn into a running server.

## Lessons learned

| Problem | What I found | What was done |
|---|---|---|
| Test failover failed with `ZonalAllocationFailed` | No capacity for that VM size in zone 2. The portal showed Healthy and Protected | Changed the size of the copy. **Only a test proves that recovery works** |
| Site Recovery error `28143` | The vault's managed identity had no role on the cache storage account | Gave it two roles on that one account only (least privilege) |
| Site Recovery error `151141` | The agent did not support the VM's newer Linux kernel | Installed a kernel from Microsoft's supported list |
| Cost estimate too low | Azure Hybrid Benefit was ticked | Unticked it and recalculated. Always check what an estimate assumes |
| AzCopy `403 AuthenticationFailed` | The token was set to expire in the morning instead of the evening | Created a new token. A 403 does not always mean a wrong key |
| CSV import failed | The OS version `2012 R2` contained a letter | Read the error file and changed only that value to `6.3` |
| Portal error while deleting a VM | The page lost its connection, but Azure had saved the first step | Checked the real state before trying again |

## How it was built

- **By me in the portal and terminal:** the assessment, storage account, AzCopy copy, snapshot restore,
  VM, vault, backup, VM restore, first test failover, and checking the recovered files.
- **With scripts written and run by an AI assistant, which I approved:** starting the replication, the
  two role assignments, the kernel change, the last two test failovers and the cleanup.

All Azure resources were deleted afterwards.

## Possible improvements

- Private endpoint for the storage account, and Microsoft Entra ID instead of keys and SAS tokens
- Recovery to a second region, and capacity reservation for critical VMs
- Automatic updates for the Site Recovery agent, and controlled kernel updates
- Scheduled test failovers
- The whole setup as Bicep, like my
  [hub-and-spoke project](https://github.com/Paulyoussef01/azure-hub-spoke-network)

## Repository layout

```
assessment/     server list imported into Azure Migrate (invented)
office-server/  sample files that were migrated (invented)
docs/           screenshots and test results
```
