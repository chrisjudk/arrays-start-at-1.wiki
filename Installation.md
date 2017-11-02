## Linux
1. Switch to the /home/\<User\>/Downloads directory
```bash
cd ~/Downloads
```
2. Download the Ubuntu.sh file
	- Stable version
		```bash
		wget https://raw.githubusercontent.com/chrisjudk/arrays-start-at-1/master/Ubuntu.sh https://raw.githubusercontent.com/chrisjudk/arrays-start-at-1/master/Ubuntu.conf
		```
	- Testing version
		```bash
		wget https://raw.githubusercontent.com/chrisjudk/arrays-start-at-1/testing/Ubuntu.sh https://raw.githubusercontent.com/chrisjudk/arrays-start-at-1/testing/Ubuntu.conf
		```
3. Change ownership to root user
```bash
sudo chown root:root ./Ubuntu.sh ./Ubuntu.conf
```
4. Change execute permissions to 770
```bash
sudo chmod 770 ./Ubuntu.sh ./Ubuntu.conf
```
5. Edit the config file (if needed) \[nano or gedit may be used in place of vi\]
```bash
sudo vi ./Ubuntu.conf
```
6. Run the file
```bash
sudo ./Ubuntu.sh
```

***

## Windows
This section of the project has not been added yet. Check back later for more info.