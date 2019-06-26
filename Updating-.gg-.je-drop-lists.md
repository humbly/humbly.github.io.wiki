When we receive a Droplist Report email...

1) log into the app-park-io-PRIMARY server
2) $ sudo su root
4) # vim ggimport.csv
5) copy and paste the domains,drop date list from the email into this file
6) # cd /var/www/app.park.io/app && Console/cake import_domains_csv /home/ec2-user/ggimport.csv