# Practice: Managing Linux File System

## Key Takeaways
By the end of the exercise, you will learn the:-
- Ability to navigate the file system
- Ability to manage disk partitions.
- Ability to create, delete, and set up new filesystem to the disk partition.

## Practice Exercise 1: Partition and Mounting
> Take screenshots of the commands executed in the Linux Terminal along with its response, which will be used for submission.

As a system administrator, you have decided to create 2 separate partitions of 1GB each. Assign filesystem and mount them under the sales department and the finance department, respectively.​
After a few days, you notice that the 'finance' department requires no disk space because they started to use cloud storage to save the data. ​​


​
### Task 1: Create, format, and mount Logical Partitions

- Create two logical partitions of size 1 GB each using the `fdisk` utility.​
    - First, you need to create an extended partition of the entire available disk space (10GB), followed by two 1GB each logical partitions within the extended partition.
- Assign *ext4* filesystem to both of the partitions once it is created, using `sudo mkfs.ext4 <partition_path>` command (replace `<partition_path>` with appropriate value like `/dev/sdb5`).​
- Create two directories with the names of *sales* and *finance* inside the `/home` directory.​
- Mount both of the partition's on the directory `/home/sales` and `/home/finance`, respectively. using the `sudo mount <partition_path> <directory_to_mount>` command 
- Check the partitions are available in specific mount points using command the `lsblk -f`.


### Task 2: Persistent mounting of the partitions

- Open the `/etc/fstab` file and declare a new mount for the newly created partitions.
- Save and write the `/etc/fstab` 
- Run the `sudo fsck <partition_path>` command to check for any errors.
- Run the command `sudo mount -a`, for the mounts to be set up as provided in the `/etc/fstab` file.
- Check the partitions are available in specific mount points using the command `lsblk -f` 



### Task 3: Unmount and delete the partition
- Check the partitions are available in specific mount points using the command `lsblk -f` 
- Unmount the partition mounted on `/home/finance` using the command `sudo umount <directory_path_mounted>`.
- Verify the mount has been removed by using the command `lsblk -f`.
- Delete the partition that was used for *finance* by following the commands in the `fdisk` utility and mentioning the correct partition number in the steps provided in `fdisk`.
- Verify that the mount is removed by using the command `lsblk -f`.
- Remove the persistent mount declarations inside the `/etc/fstab` file for the finance mount path.
- Run the command `sudo mount -a`, for the mounts to be set up as newly updated in the `/etc/fstab` file.

# Submission Instruction

Refer to the [Submission Instruction](https://myrepos.stackroute.niit.com/cy-cd-workspace/additional-documents/reference-guides/-/blob/master/soution-submission-WebIDE.pdf) and upload the solution screenshots in the boilerplate.      
Path: ./Solution/<image file>

