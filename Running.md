## This page is in active construction, so not everything is outlined

## First run

### Clone repo (or just download i dont care :P)

`git clone https://github.com/LiDNY/rp.lidny.git`

### Copy the .env template and change it to your needs

`cp env.template .env`

### Run

Run `sbt run`

### Language

This website has 2 languages, when changing between them, it might redirect to rp.lidny.org, to change this, edit the [config file](https://github.com/LiDNY/rp.lidny/blob/main/app/utils/Config.java#L104) and [HomeController](https://github.com/LiDNY/rp.lidny/blob/b8f6b5a3f35aff3c0b42b2f1682b5b1b704760ba/app/controllers/HomeController.java#L36) to your domain. Yes this is a patchy solution but a more proper way will be made... probably