the mount command is a *censor*
====

# The problem

The standard utility `mount`(8) as  well as the `mount` applet of busybox
used to deny the mount operation if the `euid` of the caller is not root.

Both tools did not run the `mount`(2) system call if started by a user
(if there is the `-t` option).

Why? This is not a security feature, it is the system call which has to deny
the access to privileged operations. Any limitation based on checks in user
space code is easily circunventable by writing another program.

In the contrary this miopic implementation choice make `mount` unsuitable for
virtual mount in `umvu`.

Recent versions of `mount`(8) (util-linux) do not have this check any more: the system call
decides. In `umvu` they work also for users:
```bash
$ vu_insmod vufuse
$ mount -t vufuse2fs /tmp/linux.img /mnt
$ ls /mnt
bin  dev  etc  linuxrc  lost+found  proc  root  sbin  sys  usr
$ vuumount /mnt
```
(`umount`(8) still refuses to unmount virtual file systems mounted by users, use `vuumount`).

`busybox mount` still returns:
```bash
$ busybox mount -t vufuse2fs /tmp/linux.img /mnt
mount: permission denied (are you root?)
```

# Workaround

We had to implement a more *permissive* mount:
```
$ vumount -t vufuse2fs /tmp/linux.img /mnt
```
`vumount` can be used instead of `mount` (but it has less options).

Alternatively it if possible to *fake* root and use the standard tools:
```
$ vu_insmod unrealuidgid
$ vusu -
# mount -t vufuse2fs /tmp/linux.img /mnt
```

Note: `busybox mount` tries to set up a loop device when the source is a file:
as a fake root it can mount virtual block devices (e.g. those provided by
[vudev](/tutorials/vudev.md)), not file system images.

# Please

...avoid unnecessary preventive checks. Let the system calls do their job and decide
what is permitted and what is denied. 
