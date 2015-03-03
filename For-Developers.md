# Overview of Tools We Use

## Docker

Docker allows you to build, ship and run applications easily. Dockerized applications can be run by any machine that knows how to run docker containers, so it limits the amount of configuration management you need to do. 

for example, if the portal is developed on person A's machine and requires environment variables X, Y, Z to be set a certain way and specific versions of rails and each gem to be installed you can specify this in your Dockerfile and build your docker container. now when you run this application on ec2 or wherever you choose to host the application you dont need to worry about configuring the machine specifically to fit the needs of your application because docker is insulating your application.

for more resources to understand docker look here
 - [Docker Website](https://www.docker.com/whatisdocker/)
 - [Base Docker Rails Image](https://github.com/docker-training/notes)
   - We actually used this one for the current __pbl-portal-new__
 - [Base Docker Wordpress Image](https://github.com/tutumcloud/tutum-docker-wordpress)

## Database
Your database the data of your application. For example saving members, events, attendance history, points, etc...



### Postgres

We are using a Postgres database

 - docker pull davidbliu/postgres
 - docker run davidbliu/postgres
   - need to set environment variables and ports for this to work
   - p 5432:5432 
   - v /local_volume_name:/data 
   - e USER="david" 
   - e DB="ucbpblmembersportal_development" 
   - e PASS="password" davidbliu/postgres

## Ruby on Rails
framework for developing web applications

## EC2 (or any other hosting environment)
Hosts our web applications

## Wordpress


# Setting Up The Portal
[video of dliu settting up portal](https://www.youtube.com/watch?v=XS_W59F4xFI&list=UUHdL3RoDfjRWCpDVYfJ0-5w)

### Steps to setting up the portal locally
 - make a volume where you want to store db data
    - for example mkdir /local_volume_name
 - run postgres db
    - docker pull davidbliu/postgres
    - sudo docker run -d --name='postgres-django' -p 5432:5432 -v /local_volume_name:/data -e USER="david" -e  DB="ucbpblmembersportal_development" -e PASS="password" davidbliu/postgres
    - createdb -h localhost -p 5432 -U david ucbpblmembersportal_development
    - if you need to download postgres client:
      - sudo apt-get install postgresql-9.3 postgresql-client-9.3
    - load old dumped data into database
    - psql -h localhost -p 5432 -U david ucbpblmembersportal_development < end_of_fall_2014.dump'''
 - pull portal from github
 - modify setenv.sh file in project root
   - set correct PG_PORT (usually its 5432 unless u changed it)
   - set correct rails port (usually 3000). i used 51394 because i am using port forwarding between virtual machine and real machine
   - run “source setenv.sh” to change env variables according to setenv.sh script
 - rails s
 - should now be able to see portal ish


# Convenience Things
## Backing up postgres db

### ec2 (2/23/2015)
 - ssh into ec2 machine
   - ssh -i boomboompow.pem ubuntu@54.191.89.26
 - backup the db
   - pg_dump -h localhost -p 5432 -U david ucbpblmembersportal_development > month_day_year.dump
 - scp the dump file onto your machine
   - exit the ec2 machine
   - scp -i boomboompow.pem ubuntu@54.191.89.26:/home/ubuntu/month_day_year.dump .
   - you can change . to whatever location on your machine you'd like to save it to
 - __put the dump file somewhere public__


## kill all processes running on same port
kill $(lsof -i tcp:3000 | tail -n +2 | awk '{ print $2 }')

## killing a nohup process
 - ps -ef |grep nohup
 - got process id 22182
 - kill -9 22182

## windows

- __cant install thin__
  - eventmachine changed was 1.0.3 
- libv8 change
