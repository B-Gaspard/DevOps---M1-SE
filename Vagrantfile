# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/focal64"

  # 1. NETWORK PORT FORWARDING
  # Forward Jenkins (default port 8080) so you can access it via localhost:8080 on Windows
  config.vm.network "forwarded_port", guest: 8080, host: 9090

  # Forward your web app port (assuming standard port 5000 or 3000, let's use 5000)
  config.vm.network "forwarded_port", guest: 5000, host: 5000


  # 2. SYNCHRONIZED DIRECTORY (Fulfills Step 4 of the lab)
  # This shares a folder named 'shared' in your Windows project folder with the VM
  config.vm.synced_folder "./shared", "/home/vagrant/shared", create: true


  # 3. VIRTUALBOX RESOURCE TWEAKS
  # Jenkins requires a decent chunk of RAM, so let's bump it up to 2GB
  config.vm.provider "virtualbox" do |vb|
     vb.memory = "2048"
     vb.cpus = 2
  end

end
