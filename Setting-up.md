# Setting up an example LAMP app using VagrantEasy

By following the instructions detailed in this document you should be able to set up a PHP sample site within an Ubuntu guest machine provisioned with Apache, MySQL and PHP; all automagically setup by VagrantEasy's pre-packaged Vagrantfile and scripts.

## Dependencies

* Virtualbox >= 4.3.10 - [Downloads](https://www.virtualbox.org/wiki/Downloads)
* Vagrant >= 1.5.4 - [Downloads](http://www.vagrantup.com/downloads.html)
* Vagrant-bindfs >= 0.3.1 - [Docs](https://github.com/gael-ian/vagrant-bindfs) (Windows users may skip this)

### !!! BEFORE YOU CONTINUE !!!

If you do not know what **Vagrant** is or how it relates to **VirtualBox** we strongly suggest you take a minute to read this: [Why Vagrant?](http://docs.vagrantup.com/v2/why-vagrant/)

## Folder structure

In order to begin using VagrantEasy's LAMP stack boilerplate you need to clone both the following repositories to your host machine so that they live under the same folder:

* [VagrantEasy-LAMP](https://github.com/vagrant-easy/VagrantEasy-LAMP/)
* [VagrantEasy-LAMP-example-app](https://github.com/vagrant-easy/VagrantEasy-LAMP-example-app/)

If done correctly you should have the following folder structure:

    ┌ Some-folder/
    ├━ VagrantEasy-LAMP/
    ├━ VagrantEasy-LAMP-example-app/
    └━ ...

**NOTE:** If you plan to change the folder name of the example app from `VagrantEasy-LAMP-example-app` to `some-other-name`, you have to make sure to update the appropriate config file under the `VagrantEasy-LAMP` project.

(i.e. `VagrantEasy-LAMP/config/development.yml`)

## Getting the Box up and running

To run the box simply navigate to the `VagrantEasy-LAMP` folder and issue the following command:

    $ vagrant up

**NOTE I:** If you've never run Vagrant or have never set up an Ubuntu machine using Vagrant, it might take a really long time since it has to download the box from the Atlas cloud. This is a one-time deal only, though.

**NOTE II:** Provisioning the box takes a while since it installs Apache, MySQL, and PHP as well as it sets up the environment. Once you are happy with any changes you make to your Vagrant environment you might want to consider running `$ vagrant package` ([read more about the "vagrant package" command](http://docs.vagrantup.com/v2/cli/package.html)) in order to package your box for later usage/sharing.

## Accessing your example site

At this point your _Vagrant_ powered _Ubuntu LAMP VirtualBox_ box is up and running. But how can you tell it's truly running?

Currently the machine boots up with a fixed-ip virtualized network and by default it gets the host `example.dev` assigned to it.

We plan to automate this step in future releases, but for now you'll need to add the following to your `/etc/hosts` file (`%WINDIR%\System32\drivers\etc\hosts` in Windows) in your host machine:

    192.168.22.5	example.dev

Hit save and try to access [http://example.dev](http://example.dev) on your favorite browser.

You should now see a full-fledged PHP index file displaying our VagrantEasy logo along with some useful test information.

## OK, the site's up! What now?

If you find that you need further information on how to implement this set of tools along with one of your projects, or if you're looking into using these repositories as a base for a more complex solution and you need to understand the inner-workings of the VagrantEasy Vagrantfile, config files, and/or bash-script files, be sure to head on over to our [(Customizing guide)](https://github.com/vagrant-easy/VagrantEasy-LAMP-example-app/wiki/Customizing-guide).