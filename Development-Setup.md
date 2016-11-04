Function Machine was developed using ES6 that is compiled through Gulpjs in a Babel plugin.  The Gulpjs configuration has all the JS and CSS files being compiled into a "dist" folder.  If any changes are needed for this application, the following instructions will show you how to set up the development environment.

1. Gulp npm module is required to develop this application.  Run `npm install -g gulp` in the command line.
2. Clone the repository using the `git clone https://github.com/byuicampuscd/function-machine.git` command.
3. In the main directory of the application while in the command line, run `npm install` to install all the npm dependencies.
4. Once installed all the dependencies, in the main directory run `gulp watch` command to run the live reload server.  The `gulp watch` task is configured to only compile the scripts and css folder when changes are made.  
5. Before live changes may be seen, download the [LiveReload Extension](https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei) in Google Chrome.
6. To see the changes being made live to the application, open a browser to the `http://localhost:3000` website.  Note, to make sure the live reload is working, the extension needs to be turned on for it to work.  You can tell if the LiveReload is on if hte hollowed out circle in the middle is replaced by a small black circle in the LiveReload Extension icon.

Once the development has been setup, only make the changes in the "scripts" or "css" folder.  Once the changes are made, running Gulpjs will compile them newly into the "dist" folder.
