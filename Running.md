## This page is in active construction, so not everything is outlined

_This tutorial assumes you have basic knowledge of the Linux terminal and have [MongoDB](https://www.mongodb.com/docs/manual/installation/) installed. This was only tested on Debian._

## First run

### Clone repo (or just download i dont care :P)

`git clone https://github.com/LiDNY/rp.lidny.git`

### Copy the .env template and change it to your needs

`cp env.template .env`

### Run

_For this, you need [Java 17](https://adoptium.net/temurin/releases/?version=17) or later_

To run, just use `sbt run`

To build, use `sbt stage`, then run <directory>/target/universal/stage/bin/bahnbilder

The database gets set up automatically

### Language

This website has 2 languages, when changing between them, it might redirect to rp.lidny.org, to change this, edit the [config file](https://github.com/LiDNY/rp.lidny/blob/main/app/utils/Config.java#L104) and [HomeController](https://github.com/LiDNY/rp.lidny/blob/main/app/controllers/HomeController.java#L36) to your domain. Yes this is a patchy solution but a more proper way will be made... probably