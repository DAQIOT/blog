<https://zhuanlan.zhihu.com/p/1890444977017963524>
As a professional provider of IoT, Data Acquisition, and solution, I am a data acquisition IoT editor *daq-iot* Here is an introduction to the following content, and we sincerely welcome everyone to discuss and exchange ideas.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/3e/3e546e8e8ac3bcd5.jpg)
As a professional provider of IoT data collection solutions, daq-iot, the [data acquisition](https://zhida.zhihu.com/search?content_id=255864208&content_type=Article&match_order=1&q=data+acquisition&zhida_source=entity) and IoT editor, will introduce the following content here and sincerely welcome everyone to discuss and communicate.
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/59/5996fa02705d1bab.jpg)
## prepare
install[InfluxDB](https://zhida.zhihu.com/search?content_id=255864208&content_type=Article&match_order=1&q=InfluxDB&zhida_source=entity)Package needed`root`Or it can only be done with administrator privileges.
### network
InfluxDB defaults to using the following network ports:
* TCP port`8086`HTTP API communication between client and server for InfluxDB
* TCP port`8088`Use RPC services for backing up and restoring data
In addition, InfluxDB also provides multiple plugins that may require custom ports, so the port mapping can be modified through configuration files. For the default installed InfluxDB, this configuration file is located in`/etc/influxdb/influxdb.conf`。
### NTP
InfluxDB uses server local time to timestamp data, and it is in UTC time zone. And use NTP to synchronize the time between servers. If the servers' clocks are not synchronized through NTP, the timestamp of the data written to InfluxDB may be inaccurate.
## install
For users who do not want to install it, you can use the cloud products provided by inluxdata company (help them advertise, after all, open source is not easy).
### Debain & Ubuntu
Debian and Ubuntu users can directly use`apt-get`Package management is used to install the latest version of InfluxDB.
For Ubuntu users, the following command can be used to add the InfluxDB repository
```
curl -sL https://repos.influxdata.com/influxdb.key | sudo apt-key add -
source /etc/lsb-release
echo "deb https://repos.influxdata.com/${DISTRIB_ID,,} ${DISTRIB_CODENAME} stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
```
Debian users can use the following command:
```
curl -sL https://repos.influxdata.com/influxdb.key | sudo apt-key add -
source /etc/os-release
test $VERSION_ID = "7" && echo "deb https://repos.influxdata.com/debian wheezy stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
test $VERSION_ID = "8" && echo "deb https://repos.influxdata.com/debian jessie stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
```
Then install and run the InfluxDB service:
```
sudo apt-get update && sudo apt-get install influxdb
sudo service influxdb start
```
If your system can be used[Systemd](https://zhida.zhihu.com/search?content_id=255864208&content_type=Article&match_order=1&q=Systemd&zhida_source=entity)(For example, Ubuntu 15.04+, Debian 8+), you can also start it like this:
```
sudo apt-get update && sudo apt-get install influxdb
sudo systemctl start influxdb
```
### RedHat & CentOS
RedHat and CentOS users can directly use`yum`Package management is used to install the latest version of InfluxDB.
```
cat <<EOF | sudo tee /etc/yum.repos.d/influxdb.repo
[influxdb]
name = InfluxDB Repository - RHEL \$releasever
baseurl = https://repos.influxdata.com/rhel/\$releasever/\$basearch/stable
enabled = 1
gpgcheck = 1
gpgkey = https://repos.influxdata.com/influxdb.key
EOF
```
Once added`yum`In the source, you can run the following command to install and start the InfluxDB service:
```
sudo yum install influxdb
sudo service influxdb start
```
If your system can use Systemd (such as CentOS 7+, RHEL 7+), you can also start it like this:
```
sudo yum install influxdb
sudo systemctl start influxdb
```
### MAC OS X
Users of OS X 10.8 or higher can use Homebrew to install InfluxDB; Once`brew`Installed, you can use the following command to install InfluxDB:
```
brew update
brew install influxdb
```
After logging in, use`launchd`Before starting InfluxDB, run:
```
ln -sfv /usr/local/opt/influxdb/*.plist ~/Library/LaunchAgents
```
Then run InfluxDB:
```
launchctl load ~/Library/LaunchAgents/homebrew.mxcl.influxdb.plist
```
If you don't want to use or don't need to launch CTLs, you can directly run the following command in the terminal to start InfluxDB:
```
influxd -config /usr/local/etc/influxdb.conf
```
## configuration
After installation, each configuration file has default configurations, which can be accessed through commands`influxd config`Come and view these default configurations.
In the configuration file`/etc/influxdb/influxdb.conf`Most of the configurations have been commented out, and all of these commented out configurations are determined by internal default values. Any configuration without annotations in the configuration file can be used to override the internal default values. It should be noted that the local configuration file does not need to include every configuration.
There are two ways to run InfluxDB with a custom configuration file:
* During operation, optional parameters are used`-config`To specify:
```
influxd -config /etc/influxdb/influxdb.conf
```
* Set environment variables`INFLUXDB_CONFIG_PATH`To specify, for example:
```
echo $INFLUXDB_CONFIG_PATH
/etc/influxdb/influxdb.conf
influxd
```
among them`-config`The priority of is higher than that of environment variables.
For a more detailed configuration explanation, please proceed to the next step[configuration](https://link.zhihu.com/?target=https%3A//jasper-zhang1.gitbooks.io/influxdb/content/Introduction/installation.html)file.
## Hosted on AWS
### Hardware
We recommend using two SSD volumes, one for`influxdb/wal`One is for`influxdb/data`Based on your workload, each volume should have approximately 1k-3k IOPS.`influxdb/data`Volumes should have more disk space and lower IOPS, while`influxdb/wal`On the contrary, volumes have less disk space but higher IOPS.
Each machine should have no less than 8GB of memory.
On AWS[R4 model](https://zhida.zhihu.com/search?content_id=255864208&content_type=Article&match_order=1&q=R4%E5%9E%8B%E5%8F%B7&zhida_source=entity)We saw the best performance on the machine because this model provides much more memory than the C3/C4 and M4 models.
### Configure AWS instance
This example assumes that you are using two SSD volumes and have installed them correctly. This example also assumes that each volume is installed in`/mnt/influx`and`/mnt/db`Up there. How to install, please refer to the documentation provided by Amazon[Add a volume to your AWS instance](https://link.zhihu.com/?target=http%3A//docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-attaching-volume.html)。
### configuration file
You need to modify the configuration file for each InfluxDB instance:
```
...
[meta]
  dir = "/mnt/db/meta"
  ...
...
[data]
  dir = "/mnt/db/data"
  ...
wal-dir = "/mnt/influx/wal"
  ...
...
[hinted-handoff]
    ...
dir = "/mnt/db/hh"
    ...
```
### authority
If InfluxDB does not use standard folders for data and configuration files, you need to ensure that the file system permissions are correct:
```
chown influxdb:influxdb /mnt/influx
chown influxdb:influxdb /mnt/db
```