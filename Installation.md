# Installation
## Step 1 - Download
> Feel free to download the framework using any of the following solutions :

**Using Download Link**
* https://github.com/Blackoutzz-Engineering/php-framework/archive/master.zip

***

**Using Terminal**
* `git clone https://github.com/Blackoutzz-Engineering/php-framework.git`
* `git clone git@github.com:Blackoutzz-Engineering/php-framework.git`

***

**Using Composer**

To use composer you need to have installed already, if you need help to install it, click [here](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-macos)

Then create a json file named **composer.json** within your project folder with the content below.

`
{
    "require":
    {
        "blackoutzz/framework":"dev-master"
    }
}
`

The final step is only to run this command within your terminal. `composer install`
> Make sure to be in the folder containing your **composer.json** file.

## Step 2 - Prepare

## Step 3 - Deploy

**Using Docker**

All you need to do is to run this command within the project folder where you should see a file named **docker-compose.yml**.
* `docker-compose up`
