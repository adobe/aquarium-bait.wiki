Aquarium Bait - is the source of images for the [Aquarium](https://github.com/adobe/aquarium-fish/wiki/Aquarium) distributed resource management system. It provides a way to build images, upload them to artifact storage and use them to run static or dynamic environments to serve various workloads.

> CO: Bait - is what the Fish eats

It uses Packer and simplified Ansible scripts to easy the image building, support and changes watch processes. This is at most important for the huge organizations with multiple employees and projects to maintain the environments in the most efficient way.

## Build process

[[img/Aquarium_Bait-image_building_process.png|alt=Aquarium Bait - Image building process]]

The question "how the images built?" is not that easy to answer - it's for sure the matter of confidence, because noone wants their images (even the short-live dynamic ones) to be contaminated with unneeded software. That's why we using only the trusted sources for the images - immutable ISO files or well-known docker images for base OS image.

In order to be sure the environment will not be contaminated from outside or inside we're using the hostonly network, which doesn't allow a direct network access to outside of the Host and at the same time allows Host to connect to the VM and manipulate it. For example when MacOS or Windows starts up the first thing it's doing - is connecting to the mothership and passing the information about itself, checking the updates and so on - it's really bad for the one who wants reproducibility of the images build system.

But we still need to get the artifacts from outside, right? That's why we using Ansible - it allows us to relatively simple connect to the VM and execute on the Host side too. So we downloading the artifacts to the Host and after that uploading them to VM.

### Optimizations

Only a couple of major optimizations was planned for Bait:
* **Layering** - the images are forming a tree where Base OS is a root and there are multiple branches on top of it
* **Compression** - using the tar.xz for it's highest compression rate and multithread pack/unpack

Both those optimizations allows us to save the storage space, reuse the images which are not modifying often to not reload or rebuild them each time.

[[img/Aquarium_Bait-images_and_labels_lifecycle.png|alt=Aquarium Bait - Images and Labels lifecycle]]

The complex optimizations (like removing system files) are mostly skipped due to their potential instability and undefined behavior, but some unnecessary services could be stopped.

## Exceptions

Some of the environments - like the Test ones, can not be executed as VM. Of course here is a lot of ideas "how", but the general case - they are not. For example some of the unit tests we're executing actually using ML MacOS interfaces, which are poorly (read "not") implemented even with their own paravirt GPU driver or performance issues, where HW can execute 5 iOS simulators in parallel and VM only 1 or 2.

But if you have a strong separation between the tests on "Requiring/Not requiring HW devices" - you can use VMs to mimic the different user environments for executing test pipelines, just be ready to the issues where you will need to use Aquarium "Native environments" (still in discussion) to run.
