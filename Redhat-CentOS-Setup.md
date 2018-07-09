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

# Checkout the latest release
Click here: https://github.com/camsys/otp-buddy/releases for a full list of official releases.

Here is an example of how to checkout the v0.1.0 release.
```
git checkout tags/v0.1.0 -b 0.1.0
```
This will checkout the `v0.1.0` release and put you on a new branch called `0.1.0`.

# Configure secrets.yml

In the `otp-buddy` directory run the following:

```
RAILS_ENV=production rake secret
```
That will print out a big long string.

Then edit the `config/secrets.yml` file (If it doesn’t exist you can create it).  Paste in the two lines below:

```
production:
  secret_key_base: THE-BIG-LONG-STRING-FROM-THE-PREVIOUS-COMMAND
````
Note: These instructions were copied from [here](https://stackoverflow.com/questions/23180650/how-to-solve-error-missing-secret-key-base-for-production-environment-rai).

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

Initialize the DB schema by running the following:

```
RAILS_ENV=production rake db:schema:load
```


# Passenger and Nginx
This setup guide is based on:   https://www.phusionpassenger.com/library/install/nginx/install/oss/el7/

### Step 1: Enable EPEL

```
sudo yum install -y epel-release yum-utils
sudo yum-config-manager --enable epel
sudo yum clean all && sudo yum update -y
```

If on RHEL, do this as well.
```
sudo subscription-manager register --username $RHN_USERNAME --password $RHN_PASSWORD
POOL=`sudo subscription-manager list --available --all | sed '/^Pool ID:/!d;s/^.*: *//'`
sudo subscription-manager attach --pool="$POOL"
sudo subscription-manager repos --enable rhel-7-server-optional-rpms
```
### Step 2: repair potential system issues
```
sudo yum update -y

date
# if the output of date is wrong, please follow these instructions to install ntp
sudo yum install -y ntp
sudo chkconfig ntpd on
sudo ntpdate pool.ntp.org
sudo service ntpd start
```

### Step 3: install Passenger packages
```
sudo yum install -y pygpgme curl

sudo curl --fail -sSLo /etc/yum.repos.d/passenger.repo https://oss-binaries.phusionpassenger.com/yum/definitions/el-passenger.repo

sudo yum install -y nginx passenger || sudo yum-config-manager --enable cr && sudo yum install -y nginx passenger
```
### Step 4: enable the Passenger Nginx module and restart Nginx

#### Edit passenger.conf
Edit `/etc/nginx/conf.d/passenger.conf` to match the below:

```
passenger_root /usr/share/ruby/vendor_ruby/phusion_passenger/locations.ini;
passenger_ruby /home/centos/.rvm/gems/ruby-2.3.7/wrappers/ruby;
passenger_instance_registry_dir /var/run/passenger-instreg;
```

The `passenger_ruby` entry may be different for each installation.  To find what should be entered in that line for your installation, run the following: 

```
cd /var/otp-buddy
passenger-config --ruby-command
```
Run the following to restart the service and make these changes go into effect.
```
nginx -s reload

sudo service nginx restart
```


#### Edit nginx.conf

Edit `/etc/nginx/nginx.conf` to match the following:

```
    # For more information on configuration, see:
    #   * Official English Documentation: http://nginx.org/en/docs/
    #   * Official Russian Documentation: http://nginx.org/ru/docs/

    user  nginx;
    worker_processes  1;

    error_log  /var/log/nginx/error.log;

    pid        /run/nginx.pid;

    events {
        worker_connections  1024;
    }

    http {
        include       /etc/nginx/mime.types;
        default_type  application/octet-stream;

        log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                          '$status $body_bytes_sent "$http_referer" '
                          '"$http_user_agent" "$http_x_forwarded_for"';

        access_log  /var/log/nginx/access.log  main;

        sendfile        on;
        #tcp_nopush     on;
        keepalive_timeout  65;
        #gzip  on;

        index   index.html index.htm;

        # Load modular configuration files from the /etc/nginx/conf.d directory.
        # See http://nginx.org/en/docs/ngx_core_module.html#include
        # for more information.
        include /etc/nginx/conf.d/*.conf;

        server {
            listen       80 default_server;
            server_name  ec2-54-174-118-44.compute-1.amazonaws.com;
            root /var/otp-buddy/public;
	    passenger_enabled on;

            # Load configuration files for the default server block.
            include /etc/nginx/default.d/*.conf;

            location / {
            }

            # redirect server error pages to the static page /40x.html
            #
            error_page  404 /404.html;
            location = /40x.html {
            }

            # redirect server error pages to the static page /50x.html
            #
            error_page   500 502 503 504  /50x.html;
            location = /50x.html {
            }
        }
    }
```
The most important lines are these: 

* `server_name` this should be the url of your server
* `root` This should point to the public directory of your rails project, e.g., `/var/otp-buddy/public`
* `passenger_enabled` this should be set to `on`

#### Restart Nginx

```
nginx -s reload

sudo service nginx restart
```

### Set Security

If SE Linux is running, you may need to disable it by running

```
setenforce 0
```

### Set Directory Permissions

Use chmod to give write permissions to the /var/otp-buddy/log directory. The application logs are written to this directory.

Use chmod to give permissions (777) to the rvm ruby gems directory and its files. The location of this directory is installation-specific, but will be something like “/usr/local/rvm/gems/ruby-2.3.7/gems/”. We specifically encountered an error where the directory for the Indirizzo gem needed permissions set (“/usr/local/rvm/gems/ruby-2.3.7/gems/Indirizzo-0.1.7/”).

Refer to this guide for troubleshooting Passenger startup errors related to Ruby:
https://www.phusionpassenger.com/library/admin/nginx/troubleshooting/ruby/​

These sections are most relevant to the permissions that Passenger needs:
* ​Upon accessing the web app, Nginx reports a "Permission denied" error
* The application reports during startup that it cannot find a gem
* The Rails application reports that it's unable to start because of a permission error​

At this point you can point a browser to your server and view the OTP Buddy Admin Console.

# Final Configurations for OTP Buddy

### Set Default Settings

From the root of the otp-buddy directory `/var/otp-buddy`, run the following:
  
```
RAILS_ENV=production rake settings:update
```
This will set defaults for the following settings:
* Location of the OTP Server
* Location of the Landmarks File
* Location of the Synonyms File
* Location of the Blacklisted Places File
* URL of the OtpBuddy Server
* Global Boundary WKT

Visit the otp-buddy server on port 80 to edit this.  You will likely need to update all of the settings except for the WKT file to point to the actual locations of the files and servers for your instance.

### Update the CallNRide Boundary
From the admin page, upload the CallNRide boundary shape file. 
One example currently is hosted here: https://s3.amazonaws.com/rtd-dev-bin/otpcnr.zip

### Edit Mail Settings
In order for the Synonyms, Landmarks, Stops, and Blacklisted Places loader to send alerts, you will need to configure the mail server.

To do this create a new file at `/var/otp-buddy/config/application.yml`, and paste in the contents from below:
The specific configs will need to be edited to match your email server and google API settings.

```
defaults: &defaults
  GOOGLE_PLACES_API_KEY:    "Your Google Places API Key"
  SMTP_MAIL_ADDR:           'URL for your mail server'
  SMTP_MAIL_PORT:           '587'
  SMTP_MAIL_USER_NAME:      'you mail user name'
  SMTP_MAIL_PASSWORD:       'your mail password'
  SMTP_MAIL_FROM:           'from address e.g., admin@rtd-denver.com'

development:
  <<: *defaults

production:
  <<: *defaults

```
# Setup Updates
For new stops, landmarks, synonyms, and blacklisted places to be updated, the following task needs to be run.

```
RAILS_ENV=production rake landmarks:load_landmarks_stops_and_synonyms
```

This file can be set to run in cron job for updates.

# Updating

As new releases are rolled out (Full list here: https://github.com/camsys/otp-buddy/releases), you can update your OTP Buddy instance by doing the following.

```
cd /var/otp-buddy/
git fetch
git checkout tags/vVERSION-NUMNBER -b VERSION-NUMBER
RAILS_ENV=production rake db:migrate 
sudo service nginx restart
```
These commands will checkout the release, update the database (if needed), and restart the server.
