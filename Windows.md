# Compiling on Windows is very easy.

2. Open Command Prompt from your accessories folder.
3. Type "cd" a space, and the path to your extras/win/ folder in Kickstrap. For example, if my Kickstap folder is on my desktop, I'd type `cd Desktop/kickstrap/extras/win`.
4. Now just type 'kickstrap.' That's it! Pretty cool, eh? If you want a minified file too, type 'kickstrap.min'.

Huge thanks goes to [Duncan Smart](https://github.com/duncansmart/less.js-windows) for making this less compilation possible.

Some cool solutions for .NET/Visual Studio devs here: http://blog.dotsmart.net/2010/11/26/running-the-less-js-command-line-compiler-on-windows/ (See bottom of page)

If you get an error that says "'eval' is null or not an object," in the /less folder of Kickstrap, open `mixins.less` and [make this edit](https://github.com/cloudhead/less.js/issues/741#issuecomment-5650138). You only have to do this once.