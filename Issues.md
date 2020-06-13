* dependency github-latest
As it is old, it requires an old version of 'semver' - sementic version -, so after 'npm install' you will be noticed of this vulnerability. We should then install a newer version of 'semver'. To do that : delete folder 'semver' from 'node_modules' within 'MMM-MySenseHat' folder. Edit 'package.json' from 'github-latest', under 'dependencies', on the line concerning 'semver' :  
<br>
 "dependencies": {
    "semver": "^7.0.0"
  },
<br>
and redo 'npm install' from 'MMM-MySenseHat' folder.
<br>
There is certainly an other way to do it, but this one works.