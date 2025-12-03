Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"



# Configuration for 1st machine 
config.vm.define "controller" do |controller|
  controller.vm.hostname = "controller"
  controller.vm.network "private_network", ip: "192.168.56.10"
end

# Configuration for 2nd machine 
config.vm.define "target1" do |target|
  target.vm.hostname = "target1"
  target.vm.network "private_network", ip: "192.168.56.20"
end
end
