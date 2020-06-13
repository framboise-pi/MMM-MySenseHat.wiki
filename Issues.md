check your /home/pi/.pm2/log/
<br>
## NODE COMPILING VERSION ERROR
    This could happen after a <code>npm install</code> of MMM-MySenseHat module.
<br>Open terminal, in MMM-MySenseHat folder and type :
<br><code> ./node_modules/.bin/electron-rebuild</code>
<br>I had this kind of issue caused by 'ioctl'.
<br>

## dependency github-latest
<br>
As it is old, it calls to a too old version dependency : 'semver' - sementic version -.
<br>
After 'npm install' you will be noticed of this vulnerability. We should then install a newer version of 'semver'. To do that : delete folder 'semver' from 'node_modules' within 'MMM-MySenseHat' folder. Edit 'package.json' from 'github-latest', under 'dependencies', on the line concerning 'semver' :  
<br>
 "dependencies": {
    "semver": "^7.0.0"
  },
<br>
and redo 'npm install' from 'MMM-MySenseHat' folder.
<br>
There is certainly an other way to do it, but this one works.