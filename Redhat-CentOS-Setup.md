This documentation will guide you through setting up OtpBuddy on a CentOS server with an Oracle DB using Passenger and Nginx.

# Install Prerequisites 

Login to the server via ssh or your preferred method.

### Execute the following commands to download prerequisite packages. 
```
yum install gcc-c++ patch readline readline-devel zlib zlib-devel
yum install libyaml-devel libffi-devel openssl-devel make
yum install bzip2 autoconf automake libtool bison iconv-devel sqlite-devel
yum install https://download1.rpmfusion.org/free/el/rpmfusion-free-release-7.noarch.rpm
yum install geos-devel
```

### Install GIT
```
yum install git
```
### Install RVM (Ruby Version Manager)
```
curl -L get.rvm.io | bash -s stable
```
To confirm that RVM was installed properly execute `rvm  --version` and confirm that it does not return an error.

A common error here: <LINK TO IT>

### Install Ruby
```
rvm install 2.3.7
```

### Set Ruby 2.3.7 as Default

```
rvm use 2.3.7 --default
```

# Download OTP Buddy
OTP Buddy will be installed in the /var directory.

```
cd /var
git clone https://github.com/camsys/otp-buddy.git
cd otp-buddy
```
<Check out procedures>

# Install the Oracle Database Tools

### Download Oracle Tools
You will have to download following tools from Oracle and store them in a temporary folder on your Otp Buddy server.
```
oracle-instantclient11.2-basic-11.2.0.4.0-1.x86_64.rpm
oracle-instantclient11.2-sqlplus-11.2.0.4.0-1.x86_64.rpm
oracle-instantclient11.2-devel-11.2.0.4.0-1.x86_64.rpm
```
These were downloaded from here:
http://www.oracle.com/technetwork/topics/linuxx86-64soft-092277.html

You will need to create an account and accept their license before downloading.

### Install Oracle Tools

`cd` into the temp directory that you created to download these tools into and execute the following command to install all three.

```
sudo yum localinstall oracle* --nogpgcheck
```

### Configure Oracle Tools

**Configure tnsnames.ora**
```
mkdir /usr/lib/oracle/11.2/client64/network/admin -p
touch /usr/lib/oracle/11.2/client64/network/admin/tnsnames.ora
```
Edit tnsname.ora to connect to your Oracle DB. A sample tnsnames.orga below shows connecting to a database called `RTDDEV`.
```
RTDDEV=
 (DESCRIPTION =
   (ADDRESS_LIST =
     (ADDRESS = (PROTOCOL = TCP)(HOST = YOUR-ORACLE-SERVER-URL.COM)(PORT = 1521))
   )
 (CONNECT_DATA =
   (SERVICE_NAME = RTDDEV)
 )
)
```

**Configure your client profile**

Create a file at this location `/etc/profile.d/client.sh`
Edit that file so that it has the following content:

```
export ORACLE_HOME=/usr/lib/oracle/11.2/client64
export PATH=$PATH:$ORACLE_HOME/bin
export LD_LIBRARY_PATH=$ORACLE_HOME/lib
export TNS_ADMIN=$ORACLE_HOME/network/admin
```
Logout and log back in or run the following:
```
sh /etc/profile.d/client.sh
```

# Install OTP Buddy Dependencies 
```
cd /var/otp-buddy
gem install bundler
bundle install --without=pg
```

# Configure Rails to use Oracle DB
Edit /var/otp-buddy/config/database.yml and replace what is there with the following snippet.

```
default: &default
 adapter: oracle_enhanced
 encoding: unicode
 # For details on connection pooling, see rails configuration guide
 # http://guides.rubyonrails.org/configuring.html#database-pooling
 pool: 5

production:
 <<: *default
 adapter: oracle_enhanced
 database: (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(Host=YOUR-DB-URL)(Port=YOUR-DB-PORT))(CONNECT_DATA=(SERVICE_NAME=YOUR-DB-NAME)))
 password: YOUR-DB-PASSWORD
 username: YOUR-DB-USERNAME
```
You will need to replace the following text to match your connection details:
```
YOUR-DB-URL
YOUR-DB-PORT
YOUR-DB-NAME (e.g., in the sample used in tnsnames.ora, we used RTDDEV)
YOUR-DB-PASSWORD
YOUR-DB-USERNAME
```

# Passenger and Nginx

# Final Configurations for OTP Buddy

# Updating

<How to update to a new release.>
