This installation is for web01 which is a Rocky Linux VM  
Step 1:  
On web01 enter root with: sudo -i  
Step 2:  
Add the osquery YUM repository  
curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery  
dnf config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo  
Step 3:  
Install Osquery  
dnf --enablerepo osquery-s3-rpm-repo install osquery -y  
Osquery should be installed meaning you can use the following commands -  
- osqueryctl
- squeryd
- osqueryi