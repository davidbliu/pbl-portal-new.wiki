# Setting Up The Portal
[video of dliu settting up portal](https://www.youtube.com/watch?v=XS_W59F4xFI&list=UUHdL3RoDfjRWCpDVYfJ0-5w)

### steps to setting up the portal
 - make a volume where you want to store db data
    - for example mkdir /local_volume_name
 - run postgres db
    - docker pull davidbliu/postgres
    sudo docker run -d --name='postgres-django' -p 5432:5432 -v /local_volume_name:/data -e USER="david" -e  DB="ucbpblmembersportal_development" -e PASS="password" davidbliu/postgres
    - createdb -h localhost -p 5432 -U david ucbpblmembersportal_development
    - load old dumped data into database
    - '''psql -h localhost -p 5432 -U david ucbpblmembersportal_development < end_of_fall_2014.dump'''
 - pull portal from github
 - modify setenv.sh file in project root
   - set correct PG_PORT (usually its 5432 unless u changed it)
   - set correct rails port (usually 3000). i used 51394 because i am using port forwarding between virtual machine and real machine
   - run “source setenv.sh” to change env variables according to setenv.sh script
 - rails s
 - should now be able to see portal ish

# Deployment

# Backing up postgres db