If performance is a big issue, there are several ways to reduce the overall size of QuickShare components.

####jQuery

Instead of including all of jQuery, you could use another jQuery-like libraries (such as [Zepto](http://zeptojs.com/)). The only jQuery functions that are used by QuickShare are:

* [$()](https://api.jquery.com/jquery/)
* [find()](https://api.jquery.com/find/)
* [children()](https://api.jquery.com/children/)
* [addClass()](https://api.jquery.com/addclass/)
* [attr()](https://api.jquery.com/attr/)
* [data()](https://api.jquery.com/data/)

Note in order for QuickShare to work, any replacement jQuery library would require the definition of these functions in an exposed variable called `jQuery`.

####QuickShare

If you do not intend to use all of the social media plug-ins available through QuickShare, a really simple way of reducing the size and clutter of the library is to remove the unnecessary code for unused social plug-ins. In order to do this, first you will need to download the project and edit the Gruntfile. The structure of the library is such that each social media plug-in is defined in its own JavaScript file in the `build/services` directory.

Go in to the Gruntfile and look for the lines:

```JavaScript
concat: {
      options: {
        separator: ';\n'
      },
      build : {
        src: ['build/utilities.js','build/services/*.js','build/quickshare.js'],
        dest: 'build/quickshare.concat.js',
        nonull: true
      },
      ...
```

Edit the line beginning with `src`. For example, if you only want to include Twitter, edit it to say

```JavaScript
src: ['build/utilities.js','build/services/twitter.js','build/quickshare.js']
```

You can list each file independently, or look at the [reference](https://github.com/gruntjs/grunt-contrib-concat) to use wildcards. Note that the files you wish to include **must be between** the `utilities.js` and `quickshare.js` files.

*If you do not wish to edit the Gruntfile, you could instead delete the services you **don't** need from the `build/services` folder*

To rebuild the library, call `grunt build`. If you also want to minify the library, call `grunt minify` after building.

*Don't forget to `npm install` from within the QuickShare directory if you have just cloned the repo (Hint: you will also need node and npm)*