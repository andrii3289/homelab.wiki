Welcome to the homelab wiki!

This script will help you to spin-up your VM just in seconds.<br>
Requirements: working KVM and cloud-image-utils(for creating cloud-init image).<br>
You can choose between two options: ubuntu or centos based images, which you can find at: <br>
[ubuntu](https://cloud-images.ubuntu.com/), [centos](https://cloud.centos.org/centos/).<br>
After download you probably need to resize your image, you can do it with: <br>
`qemu-img resize <your_image> +10G`.<br>
After this replace in `launcher.sh` `<your_work_dir>` with directory where VM's files should be placed,`<your_ubuntu_image>` with path to your ubuntu image and respectively `<your_centos_image>` to centos image.<br>
Then replace `<your_ssh_pub_key>` with your ssh key public part.<br>
Your are almost done!<br>
In `virt-install --import --name "$HOSTNAME" --ram 256 --vcpus 1 --disk \
    "$HOSTNAME".qcow2,format=qcow2,bus=virtio --disk init_"$HOSTNAME".img,device=cdrom --network \
    bridge=virbr0,model=virtio --noautoconsole` you can adjust VM details, such as vCPU and RAM amount.<br>
For convenience I can recommend to place launcher.sh and ip_finder.sh under some directory from `$PATH`.<br>
For launching VM run `launcher create(for ubuntu)|create2(for centos) <name_of_vm>`, for deleting `launcher delete <name_of_vm>`.