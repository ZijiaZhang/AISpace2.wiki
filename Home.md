Welcome to the AISpace2 wiki!

# What's different

## Added Set Up Option for docker
- Will not interfere with installed Python
- Work on different platforms
- ...

### Usage
- Make sure you have docker set up
- Clone the repo
```
git clone https://github.com/ZijiaZhang/AISpace2.git
cd AISpace2
```
- Before the first run, execute the command
```
make docker-setup
``` 
- Now you have the container seted up, to launch the app afterwards, execute the command
```
make docker-run
```
- Open your browser and navigate to 
```
localhost:8080
```

### Known Issue
- Need to resize the browser for the plot to show up when using Chrome.

### FAQ
1. **I get error when running `make` on MacOS:**
```
xcrun: error: invalid active developer path (/Library/Developer/CommandLineTools), missing xcrun at: /Library/Developer/CommandLineTools/usr/bin/xcrun
```
**Solution:**
Run `xcode-select --install` to install xcode developer tools.

2. **I got an error when building jupyter lab**

**Solution:** This might be caused by the some bug(?) in node memory option. 

Please try using the "force-install" option: ```make docker-force-setup```.
