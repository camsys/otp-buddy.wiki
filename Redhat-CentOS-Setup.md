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
### Install Ruby
```
curl -L get.rvm.io | bash -s stable
```
A common error here: <LINK TO IT>