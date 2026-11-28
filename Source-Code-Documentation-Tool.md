<html>
<body>
<!--StartFragment--><h1><span>6. Source Code Documentation Tools</span></h1><h2><span>6.1 Selected tool and purpose</span></h2><p><span>JSDoc converts JavaScript comments into formatted HTML reference pages. It is a good match for this project because the backend and shared utilities are written in JavaScript. A docs command already exists at the project on npm, as does a jsdoc.json. It only documents the source code, not "test the software" or send API calls.</span></p><p><span>Added class level jsdoc comments on ItemService and SuggestionService so the generated pages show these classes and their methods. The comments of the present method were kept, and no executable code was changed.</span></p><p><span>These comments have been added locally and are not present in the GitHub ZIP provided. They will need to be checked in to the repository so that other team members can create the same documentation pages.</span></p><h2><span>6.2 Installation and setup</span></h2><p><span>Open a terminal window, change into the project folder with package.json (assumed to have Node.js and npm installed): Execute the following to install the locked dependencies, check for jsdoc, and build pages:</span></p><pre><code><span>npm ci
npm ls jsdoc --depth=0
npm run docs</span></code></pre><p><span>JSDoc is listed as a development dependency in package.json. The version range is ^4.0.3. The installed version can be checked using npm ls jsdoc --depth=0.</span></p><p><strong><span>Source: package.json; dependency excerpt</span></strong></p><pre><code><span>{
  "devDependencies": {
    "eslint": "^9.0.0",
    "jest": "^29.7.0",
    "jsdoc": "^4.0.3"
  }
}</span></code></pre><p><span>The build used JSDoc 4.0.5 and Node.js v24.22.3. The ^4.0.3 entry in package.json is the allowed version range, not the exact installed version. The recorded build was performed while preparing this documentation.</span></p><h2><span>6.3 Build configuration</span></h2><p><strong><span>Source: jsdoc.json; expanded formatting</span></strong></p><pre><code><span>{
  "source": {
    "include": ["src", "config"],
    "includePattern": ".+\\.js$"
  },
  "opts": {
    "recurse": true,
    "destination": "docs/api"
  }
}</span></code></pre><p><span>It parses JavaScript files in src/ and config/ (and subdirectories). The output is written to docs/api. Files in public/ and tests/ and server.js, are outside of these input folders and thus are not part of this doc build.</span></p><h2><span>6.4 Documentation format and conventions</span></h2><p><span>Put a JSDoc block immediately before the thing it documents. Start the block with /** end with */. The parameter names should be the same as in the code. Describe the inputs, return value and possible errors. Pay special attention to methods that change stock quantities.</span></p>
Element | Purpose in this project
-- | --
Summary | Explains the method and relevant SRS story
@class | Names a class for the generated reference
@param {type} name | Describes an input and its meaning
@returns {type} | Describes the result
@throws {Error} | Describes a business validation failure

<p><span>Many existing methods use @returns {*}, which means the return type is unrestricted. Their descriptions explain the returned object. More precise object definitions could be added later with @typedef and @property. Do not include private data or credentials in examples.</span></p><h2><span>6.5 Sample documented source code</span></h2><p><span>The following excerpts show the ItemService and getItemById() method. This documentation build adds the class comment. The existing method comment describes the item id, result and error when the item is not found.</span></p><p><strong><span>Source: src/services/itemService.js; class declaration excerpt</span></strong></p><pre><code><span>/**
 * Provides item service operations for the inventory application.
 * @class ItemService
 */
class ItemService {</span></code></pre><p><strong><span>Source: src/services/itemService.js; method excerpt</span></strong></p><pre><code><span>/**
 * Finds one item by its ID.
 *
 * @param {string} id - Item ID, e.g. 'ITEM-101'.
 * @returns {*} The item object.
 * @throws {Error} If no item has this ID.
 */
getItemById(id) {
  const item = itemRepository.getById(id);
  if (!item) {
    throw new Error(`Item with ID ${id} not found.`);
  }
  return item;
}</span></code></pre><p><span>These are snippets, not a replacement source file. ItemService.html getItemById ( ) JSDoc Lists getItemById parameter, return description, error description and source link. The addItem entry also shows how to document an object parameter.</span></p><h2><span>6.6 Generated documentation output</span></h2><p><span>The command npm run docs generates HTML documentation based on the information in jsdoc.json into docs/api/. The resulting pages document the classes, methods, parameters, return values, and possible errors that are described, with pointers to the source-code.</span></p><p><span>The documentation can be opened in your browser using docs/api/index.html. Figure 6.1. Navigation class and home page. Figure 6.2 shows documentation for ItemService and Figure 6.3 shows documentation for SuggestionService. These are screenshots of the locally generated pages.</span></p><p><strong><span>Figure 6.1.</span></strong><span> JSDoc home page screenshot showing class navigation. The entry file is docs/api/index.html.</span></p><p><strong><span>Screenshot link:</span></strong><span> </span><a href="https://drive.google.com/file/d/1ybxWnvdqCYK9WYyk79j-Ks8S3R83EVrg/view?usp=drive_link"><span>Open Figure 6.1</span></a></p><p><strong><span>6.6 Generated documentation output continued.</span></strong></p><p><strong><span>Figure 6.2.</span></strong><span> ItemService documentation screenshot showing method signatures, descriptions, parameter tables and source links.</span></p><p><strong><span>Screenshot link:</span></strong><span> </span><a href="https://drive.google.com/file/d/1kmU0_URDQyh9AwWh3tFU7y2rouja5KK4/view?usp=drive_link"><span>Open Figure 6.2</span></a></p><p><strong><span>Figure 6.3.</span></strong><span> SuggestionService documentation screenshot showing the inputs, result and validation errors for suggestBatchesForItem.</span></p><p><strong><span>Screenshot link:</span></strong><span> </span><a href="https://drive.google.com/file/d/1kJgjOFghiy7ipPTIxTUqwgB4Px-ksnbG/view?usp=drive_link"><span>Open Figure 6.3</span></a></p><h2><span>6.7 Reproduction and maintenance</span></h2><p><span>Use the project files and the jsdoc.json configuration to regenerate the documentation. Make sure the local class level comments are there before running the build.</span></p><ol start="1"><li><p><span>Work on a separate documentation branch and keep a copy of the existing project.</span></p></li><li><p><span>Check the annotated-source files before copying to the corresponding project paths. They match the uploaded ZIP, merge comments manually if the project changed since then.</span></p></li><li><p><span>Include package.json, package-lock.json and jsdoc.json from the corresponding project. npm ci to install dependencies.</span></p></li><li><p><span>In the root of the project run npm run docs. Open docs/api/index.html. On Windows PowerShell, Start-Process .\docs\api\index.html will open the generated site.</span></p></li><li><p><span>Check ItemService and SuggestionService. If browser/terminal screens are needed take screen shots of their method pages and the success command output.</span></p></li><li><p><span>If you change a method signature or business rule, update the comment and run the build again. The HTML is a snapshot that is generated and will not automatically update.</span></p></li><li><p><span>Add this section and Section 5 as separate GitHub Wiki pages. Upload evidence images and replace relative image paths with actual uploaded Wiki image links.</span></p></li></ol><p><span>Since docs/api/ is in .gitignore so you may need to generate the documentation pages locally after cloning. The CI workflow runs lint checks and tests, but it does not generate JSDoc documentation.</span></p><h2><span>6.8 Scope and practical limitations</span></h2><p><span>JSDoc built the pages if the build was successful. This does not prove that stock calculations, permissions or other features are correct. Some methods still lack detailed comments. The current build only contains src/ and config/. Review and commit additional comments as documentation work.</span></p><p><span>It is JSON-based and has simple access to the dashboard and login based on roles. SRS: Role-based home page with summary and shortcuts; login and logout are default operations. Its implementation is explained in the following project files.</span></p><h2><span>6.9 References</span></h2><p><span>Project sources: package.json, package-lock.json, jsdoc.json, eslint.config.js, config/constants.js, public/js/app.js and the service, controller, middleware and DAL files found in the attached Smart-agricultural-product-inventory-management-system-main.zip</span></p><p><span>JSDoc official documentation:</span></p><ul><li><p><span>Configuring JSDoc with a configuration file, </span><a href="https://jsdoc.app/about-configuring-jsdoc"><span>https://jsdoc.app/about-configuring-jsdoc</span></a></p></li><li><p><span>Command-line arguments, </span><a href="https://jsdoc.app/about-commandline"><span>https://jsdoc.app/about-commandline</span></a></p></li><li><p><span>JSDoc tag index, </span><a href="https://jsdoc.app/"><span>https://jsdoc.app/</span></a></p></li></ul><p><span>Accessed 24 November 2026 in preparation of this document.</span></p><p><span>Additional sources in the repository: resources/Coding_Conventions_and_Guidelines.md, README.md, .github/workflows/ci.yml and .gitignore.</span></p><!--EndFragment-->
</body>
</html># 6. Source Code Documentation Tools

## 6.1 Selected tool and purpose

JSDoc converts JavaScript comments into formatted HTML reference pages. It is a good match for this project because the backend and shared utilities are written in JavaScript. A docs command already exists at the project on npm, as does a jsdoc.json. It only documents the source code, not "test the software" or send API calls.

Added class level jsdoc comments on ItemService and SuggestionService so the generated pages show these classes and their methods. The comments of the present method were kept, and no executable code was changed.

These comments have been added locally and are not present in the GitHub ZIP provided. They will need to be checked in to the repository so that other team members can create the same documentation pages.

## 6.2 Installation and setup

Open a terminal window, change into the project folder with package.json (assumed to have Node.js and npm installed): Execute the following to install the locked dependencies, check for jsdoc, and build pages:

```bash
npm ci
npm ls jsdoc --depth=0
npm run docs
```

JSDoc is listed as a development dependency in package.json. The version range is ^4.0.3. The installed version can be checked using npm ls jsdoc --depth=0.

**Source: package.json; dependency excerpt**

```json
{
  "devDependencies": {
    "eslint": "^9.0.0",
    "jest": "^29.7.0",
    "jsdoc": "^4.0.3"
  }
}
```

The build used JSDoc 4.0.5 and Node.js v24.22.3. The ^4.0.3 entry in package.json is the allowed version range, not the exact installed version. The recorded build was performed while preparing this documentation.

## 6.3 Build configuration

**Source: jsdoc.json; expanded formatting**

```json
{
  "source": {
    "include": ["src", "config"],
    "includePattern": ".+\\.js$"
  },
  "opts": {
    "recurse": true,
    "destination": "docs/api"
  }
}
```

It parses JavaScript files in src/ and config/ (and subdirectories). The output is written to docs/api. Files in public/ and tests/ and server.js, are outside of these input folders and thus are not part of this doc build.

## 6.4 Documentation format and conventions

Put a JSDoc block immediately before the thing it documents. Start the block with /** end with */. The parameter names should be the same as in the code. Describe the inputs, return value and possible errors. Pay special attention to methods that change stock quantities.

| Element | Purpose in this project |
|---|---|
| Summary | Explains the method and relevant SRS story |
| `@class` | Names a class for the generated reference |
| `@param {type} name` | Describes an input and its meaning |
| `@returns {type}` | Describes the result |
| `@throws {Error}` | Describes a business validation failure |

Many existing methods use @returns {*}, which means the return type is unrestricted. Their descriptions explain the returned object. More precise object definitions could be added later with @typedef and @property. Do not include private data or credentials in examples.

## 6.5 Sample documented source code

The following excerpts show the ItemService and getItemById() method. This documentation build adds the class comment. The existing method comment describes the item id, result and error when the item is not found.

**Source: src/services/itemService.js; class declaration excerpt**

```javascript
/**
 * Provides item service operations for the inventory application.
 * @class ItemService
 */
class ItemService {
```

**Source: src/services/itemService.js; method excerpt**

```javascript
/**
 * Finds one item by its ID.
 *
 * @param {string} id - Item ID, e.g. 'ITEM-101'.
 * @returns {*} The item object.
 * @throws {Error} If no item has this ID.
 */
getItemById(id) {
  const item = itemRepository.getById(id);
  if (!item) {
    throw new Error(`Item with ID ${id} not found.`);
  }
  return item;
}
```

These are snippets, not a replacement source file. ItemService.html getItemById ( ) JSDoc Lists getItemById parameter, return description, error description and source link. The addItem entry also shows how to document an object parameter.

## 6.6 Generated documentation output

The command npm run docs generates HTML documentation based on the information in jsdoc.json into docs/api/. The resulting pages document the classes, methods, parameters, return values, and possible errors that are described, with pointers to the source-code.

The documentation can be opened in your browser using docs/api/index.html. Figure 6.1. Navigation class and home page. Figure 6.2 shows documentation for ItemService and Figure 6.3 shows documentation for SuggestionService. These are screenshots of the locally generated pages.

**Figure 6.1.** JSDoc home page screenshot showing class navigation. The entry file is docs/api/index.html.

**Screenshot link:** [[Open Figure 6.1](https://drive.google.com/file/d/1ybxWnvdqCYK9WYyk79j-Ks8S3R83EVrg/view?usp=drive_link)](https://drive.google.com/file/d/1ybxWnvdqCYK9WYyk79j-Ks8S3R83EVrg/view?usp=drive_link)

**6.6 Generated documentation output continued.**

**Figure 6.2.** ItemService documentation screenshot showing method signatures, descriptions, parameter tables and source links.

**Screenshot link:** [[Open Figure 6.2](https://drive.google.com/file/d/1kmU0_URDQyh9AwWh3tFU7y2rouja5KK4/view?usp=drive_link)](https://drive.google.com/file/d/1kmU0_URDQyh9AwWh3tFU7y2rouja5KK4/view?usp=drive_link)

**Figure 6.3.** SuggestionService documentation screenshot showing the inputs, result and validation errors for suggestBatchesForItem.

**Screenshot link:** [[Open Figure 6.3](https://drive.google.com/file/d/1kJgjOFghiy7ipPTIxTUqwgB4Px-ksnbG/view?usp=drive_link)](https://drive.google.com/file/d/1kJgjOFghiy7ipPTIxTUqwgB4Px-ksnbG/view?usp=drive_link)

## 6.7 Reproduction and maintenance

Use the project files and the jsdoc.json configuration to regenerate the documentation. Make sure the local class level comments are there before running the build.

1. Work on a separate documentation branch and keep a copy of the existing project.

2. Check the annotated-source files before copying to the corresponding project paths. They match the uploaded ZIP, merge comments manually if the project changed since then.

3. Include package.json, package-lock.json and jsdoc.json from the corresponding project. npm ci to install dependencies.

4. In the root of the project run npm run docs. Open docs/api/index.html. On Windows PowerShell, Start-Process .\docs\api\index.html will open the generated site.

5. Check ItemService and SuggestionService. If browser/terminal screens are needed take screen shots of their method pages and the success command output.

6. If you change a method signature or business rule, update the comment and run the build again. The HTML is a snapshot that is generated and will not automatically update.

7. Add this section and Section 5 as separate GitHub Wiki pages. Upload evidence images and replace relative image paths with actual uploaded Wiki image links.

Since docs/api/ is in .gitignore so you may need to generate the documentation pages locally after cloning. The CI workflow runs lint checks and tests, but it does not generate JSDoc documentation.

## 6.8 Scope and practical limitations

JSDoc built the pages if the build was successful. This does not prove that stock calculations, permissions or other features are correct. Some methods still lack detailed comments. The current build only contains src/ and config/. Review and commit additional comments as documentation work.

It is JSON-based and has simple access to the dashboard and login based on roles. SRS: Role-based home page with summary and shortcuts; login and logout are default operations. Its implementation is explained in the following project files.

## 6.9 References

Project sources: package.json, package-lock.json, jsdoc.json, eslint.config.js, config/constants.js, public/js/app.js and the service, controller, middleware and DAL files found in the attached Smart-agricultural-product-inventory-management-system-main.zip

JSDoc official documentation:

- Configuring JSDoc with a configuration file, https://jsdoc.app/about-configuring-jsdoc
- Command-line arguments, https://jsdoc.app/about-commandline
- JSDoc tag index, https://jsdoc.app/

Accessed 24 November 2026 in preparation of this document.

Additional sources in the repository: resources/Coding_Conventions_and_Guidelines.md, README.md, .github/workflows/ci.yml and .gitignore.