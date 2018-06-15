This documentation will guide you through setting up OtpBuddy on a CentOS server with an Oracle DB using Passenger and Nginx.

# Install Prerequisites 

Login to the server via ssh or your preferred method.

### Execute the following commands to download prerequisite packages. 
```
yum install gcc-c++ patch readline readline-devel zlib zlib-devel
yum install libyaml-devel libffi-devel openssl-devel make
yum install bzip2 autoconf automake libtool bison iconv-devel sqlite-devel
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

# Updating

<How to update to a new release.>
