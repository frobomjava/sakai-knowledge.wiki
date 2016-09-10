1. Memory not enough while maven building and installing sakai source
    
   <solved> update MAVEN_OPTS, or JAVA_OPTS environment variable by increasing -Xmx
    
   <eg> -Xmx1024m

2. Finally, swap area not enough, that is due to not enough physical memory of virtual machine.
   <solved> update Vagrantfile
            by increasing vb.memory property.
   <eg>
          
           config.vm.provider "virtualbox" do |vb|
            #   # Display the VirtualBox GUI when booting the machine
            #   vb.gui = true
            #
            #   # Customize the amount of memory on the VM:
            vb.memory = "3000"
          end