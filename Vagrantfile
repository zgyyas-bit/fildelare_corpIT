Vagrant.configure("2") do |config|
  config.vm.box = "oraclelinux/9"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = 1024
    vb.cpus = 1
  end

  config.vm.define "server" do |server|
    server.vm.hostname = "vagrant-server"
    server.vm.network "private_network", ip: "192.168.56.20"
    server.vm.network "forwarded_port", guest: 22, host: 2230, id: "ssh", host_ip: "127.0.0.1"
  end

  config.vm.define "client1" do |client1|
    client1.vm.hostname = "vagrant-client1"
    client1.vm.network "private_network", ip: "192.168.56.21"
    client1.vm.network "forwarded_port", guest: 22, host: 2231, id: "ssh", host_ip: "127.0.0.1"
  end

  config.vm.define "client2" do |client2|
    client2.vm.hostname = "vagrant-client2"
    client2.vm.network "private_network", ip: "192.168.56.22"
    client2.vm.network "forwarded_port", guest: 22, host: 2232, id: "ssh", host_ip: "127.0.0.1"
  end
end
