1. Stop all apps

1. Move the `image-cite-colls` data into a subdirectory:

		mkdir /mnt/imgdata/imgdata
		mv /mnt/imgdata/image-cite-colls /mnt/
		imgdata/imgdata

1. Move everything under `/usr/local` to the mounted volume:

		mv /usr/local/* /mnt/imgdata/

1. Unmount the volume:

		umount /mnt/imgdata

1. Mount it on /usr/local:

		mount /dev/xvdf /usr/local

1. Test:

		ls /usr/local/tei-digital-age/README.md
	
1. Modify `/etc/fstab`, changing:

		/dev/xvdf       /mnt/imgdata        ext4    defaults,nofail,comment=imgdata 0       2
	
	to:

		/dev/xvdf       /usr/local        ext4    defaults,nofail,comment=imgdata 0       2
	
1. Remove the old image upload symlink:

		rm /var/www/imgup/upload-mnt

1. Create a new one:

		ln -s /usr/local/imgdata/image-cite-colls/prod/upload /var/www/imgup/upload-mnt
	
1. Test:

		ls /var/www/imgup/upload-mnt/2015/MAY/Tablo1.jpg
	
1. Start all apps.