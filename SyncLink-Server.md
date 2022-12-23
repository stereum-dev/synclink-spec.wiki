The **SyncLink Server** collects [SyncPoint Packages](SyncLink-Server#procspp) that will be used by the [SyncLink Client](SyncLink-Client) to provide the closest **SyncPoint** to your new Ethereum node.

1. <a href="#work">How Does the SyncLink Server Work?</a>
1. <a href="#procspp">Process Of Creating A SyncPoint Package (SPP)</a>

<a name="work" /></a>

## How Does the SyncLink Server Work?

The SyncLink Server is running multiple services in a Docker container that do (inter alia) collect Ethereum data and provide a REST API. We are still in an early phase for this project and will update this section with further details step by step as soon as they are release ready.

<a name="procspp" /></a>

## Process Of Creating A SyncPoint Package

The chart below shows a high level overview how SyncPoint Packages are created and uploaded to an external storage.

In this case a SFTP storage was used however multiple storage options are available, starting from local file system till external cloud storage.

<img src="./images/synclink-server-create-syncpoint-package-process-proposal-a3-0004.drawio.png">