Welcome to the ftplib wiki!

[2017-07-07]:
实验目的
命令行参数方式的实现
1. # cmd type:
2. # ftpemers.py emergency send path and unique file 
3. # import argparse

[2017-07-05]:
实验目的：
1. 条件服务端的权限，服务端在决定文件夹框架后，chown对于ftp用户；
2. 客户端在服务端开放的操纵权限后，上传到相应的“书架”上，upload操作；
3. 服务端决定书架上的书的去留问题，即delete操作；
        # dirs demoninated by server
	# files uploaded according to localhost
	#upload_root_dir = r'E:\backupswitch\localroot\pub'
	##ftp_download_dir (f, tar_dir, local_root)
	upload_root_dir = r'E:\backupswitch\localroot\pub'
	upload_dir = r'easy'
	os.chdir(upload_root_dir)
	f.cwd(tar_dir)
	get_local_file_(f, upload_dir)

[2017-07-03]:
实验目的：
1. 遍历本地指定目录下的所有目录及文件名；
2. 本地文件和目录同步到FTP服务器；
3. FTP服务器上传之前，释放rm -rf[之前创建的本地起始目录]


[2017-06-27]
test
