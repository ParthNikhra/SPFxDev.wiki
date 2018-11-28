# SPFxDev

**Extension - App Customizer**

Create the folder where your project will reside. `md helloworld-extension`

Open the folder `cd helloworld-extension`

Install Yeoman & Gulp `npm install -g yo gulp`

Install SharePoint generator `npm install -g @microsoft/generator-sharepoint`

Update SharePoint generator `npm update -g @microsoft/generator-sharepoint@latest`

Run SharePoint generator `yo @microsoft/sharepoint`

Select the appropriate options and you're done. Run `gulp serve` and start working on your SPFx extension.

**Classic SharePoint page**

Alternatively, we can also debug/execute our local solution in SharePoint existing pages/web parts by appending the below query string onto the page URL in browser.

`?loadSPFX=true&debug=true&enableconsolelog=true&forceAssembly=true&noredir=true&debugManifestsFile=https://localhost:4321/temp/manifests.js`

It will open the “_Allow Debug Manifests?_" window. Click on “_Load debug scripts_” to run local solution.
