Installation of terrform

chown -R  gaurav:gaurav terraform_0.11.3_linux_amd64.zip

unzip terraform_0.11.3_linux_amd64.zip 

mv terraform /usr/bin/

terraform -version

sudo apt-get install pip -y

sudo pip install --upgrade awscli


sudo pip install --upgrade awscli

then configuration of AWS CLI


1)go to AWS IAM user and select any user

2) Click  "create new access key"

3) go to ubuntu command window

4)go downloads path then click
cat aws configure

5) accessKeys.csv
then u can see access key as well secret key
one before comma is access key and post comma is secret key

6) run code
 aws configure
then put aws key id from abive step as well secret key as received from above stepre

7) aws configure list
this will show list of details for- xxxx 
profile - xxxx
access_key- xxxx
secret key - xxxx
region - xxxx


8) run command

export AWS_PROFILE=default    (#for windows replace export by set)
check using command - aws configure list
check if profile correctly set to default

9) terraform init 

to add plugins to install