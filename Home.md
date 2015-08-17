# HOW TO SETUP

## WARNING
FUNS is under development and any data structure may change without notice, that is, the next versions of FUNS
may not compatible with the previous versions. Use for testing purpose only.

## Prerequisites
'openssl' and 'curl' command should be installed in the linux system.
fuse library (libfuse-dev) is also required.

## Build
Move to fuse/src and run 'make'. Then 'dfs' is generated.

## Prepare servers
You must have the permissions to upload and download files.
Make directories '0', '1', ..., '9' in the target directory before
you mount them with 'FUNS'

## Prepare dfs.conf
The file 'dfs.conf' configures the storage servers.
The URLs of storage servers should include access id and password.
the number of servers should not be less than 3.
'blocksize', which declares the chunk size, is optional. You may omit it.

 example of dfs.conf
>    # ignores any line starts with '#' as comments  
>    server=ftp://id:password@some.ftp1.site/dir/  
>    server=ftp://id:password@some.ftp2.site/dir/  
>    server=ftp://id:password@some.ftp3.site/dir/  
>    server=https://id:password@somd.webdav1.sie/dir/  
>    server=https://id:password@somd.webdav2.sie/dir/  
>    blocksize = 102400  

## Run 'dfs'
`dfs {mounting point}`

## Special file 'dev'
'cat dev' may print out the status of the filesystem.
Writing to the file 'dev' sends some commands to the file system.

ex) `echo 'sync somefile.txt' > dev`

commands    
`sync {file}		` imediately uploads {file} to the storage servers  
`clear {file}		` removes local cache files of {file}  
`bsize {blocksize}	` sets the chuck block size  

## Etc
`fusermount -u {mounting point}` will upload the modifiled files to the storage servers and unmount the filesystem.

