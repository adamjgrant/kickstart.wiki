Currently, there is no not-shitty way to run different apps for different pages. The user must simply define the apps that will load application wide.

This document will propose one or more solutions:

## text/kickstrap

The existing difficulty with defining apps at the page level is the nature of LESS variables. They can only be set once and cannot be concatenated. 

However, the @appList is immediately converted to a JavaScript array anyway. Why not let the user define application-level apps in `kickstrap.less` while defining apps that should run in addition on the page?

This can be done as such:

    <script type="text/kickstrap">
        @appList: "chosen, pinesnotify, knockoutjs";
    </script>