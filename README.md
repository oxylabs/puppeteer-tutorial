# Puppeteer Tutorial: Scraping With a Headless Browser
## Table of Contents 

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=puppeteer-tutorial&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=puppeteer-tutorial&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=puppeteer-tutorial&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=puppeteer-tutorial&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

- [What is Puppeteer?](#what-is-puppeteer)
- [Controlling the browsers programmatically](#controlling-the-browsers-programmatically)
- [Installation](#installation)
- [Getting started with Puppeteer](#getting-started-with-puppeteer)
- [Scraping an element from a page](#scraping-an-element-from-a-page)
- [Scraping multiple elements](#scraping-multiple-elements)
- [Scraping a hotel listing page](#scraping-a-hotel-listing-page)
- [Summary](#summary)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is Puppeteer?

Puppeteer is a Node.js library that drives Chrome or Chromium through the DevTools Protocol. It
runs headless by default — the browser starts, loads pages and runs their JavaScript without ever
drawing a window — and exposes the page as an object you can query, click and screenshot.

That matters for scraping because a growing share of pages build their content in the browser. An
HTTP client receives the shell of such a page and nothing else; Puppeteer receives the page after
its scripts have run, so `page.$eval` and `page.$$` see the same DOM a person would. Python
developers are not shut out: Pyppeteer, an unofficial port covered below, bundles Chromium and
mirrors the same API on top of `asyncio`.

## Controlling the browsers programmatically

This Puppeteer tutorial will cover web scraping with Puppeteer in much detail. Puppeteer, however, is a Node.js package, making it exclusive for JavaScript developers. Python programmers, therefore, have a similar option – Pyppeteer.  

 ### Pyppeteer

Pyppeteer is an unofficial port of Puppeteer for Python. This also bundles Chromium and works smoothly with it. Pyppeteer can work with Chrome as well, similar to Puppeteer. 

The syntax is very similar as it uses the asyncio library for Python, except the syntactical differences between Python and JavaScript. Here are two scripts in JavaScript and Python that load a page and then take a screenshot of it.

Puppeteer example:

```javascript
const puppeteer = require('puppeteer');
async function main() {
  const browser = await puppeteer.launch();
  const page = await browser.newPage();
  await page.goto('https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=puppeteer-tutorial&groupid=877');
  await page.screenshot({'path': 'oxylabs_js.png'})
  await browser.close();
}
main();
```
Pyppeteer Example:

```python
import asyncio
import pyppeteer

async def main():
    browser = await pyppeteer.launch()
    page = await browser.newPage()
    await page.goto('https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=puppeteer-tutorial&groupid=877')
    await page.screenshot({'path': 'oxylabs_python.png'})
    await browser.close()
asyncio.get_event_loop().run_until_complete(main())
```

The code is very similar. For web scraping dynamic websites, Pyppeteer can be an excellent alternative to Selenium for Python developers. But for the sake of making a Puppeteer tutorial, the following sections, we will cover Puppeteer, starting with the installation.

## Installation

Before moving on with this Puppeteer tutorial, let’s get the basic tools installed. 

**Prerequisite**

There are only two pieces of software that will be needed:

Node.js (which is bundled with npm—the package manager for Node.js)

Any code editor

The only thing that you need to know about Node.js is that it is a runtime framework. This means that JavaScript code, which typically runs in a browser, can run without a browser. 
Node.js is available for Windows, Mac OS, and Linux. It can be downloaded at their official [download page](https://nodejs.org/en/download). 

### Create node.js project

Before writing any code to web scrape using node js, create a folder where JavaScript files will be stored. All the code for Puppeteer is written in .js files and is run by Node. 
Once the folder is created, navigate to this folder and run the initialization command:

```npm init -y```

This will create a package.json file in the directory. This file will contain information about the packages that are installed in this folder. The next step is to install the Node.js Packages in this folder. 

### How do you run Puppeteer

Installing Puppeteer is very easy. Just run the npm install command from the terminal. Note that the working directory should be the one which contains package.json:

```npm install puppeteer```

Note that Puppeteer is bundled with a full instance of Chromium. When it is installed, it downloads a recent version of Chromium that is guaranteed to work with the version of Puppeteer being installed. 

## Getting started with Puppeteer

Create a new file in your node project directory (the directory that contains package.json and node_modules). Save this file as example1.js and add this code:

```javascript
const puppeteer = require('puppeteer');
async function main() {
    // Add code here
}
main();`
``` 

The code above can be simplified by making the function anonymous and calling it on the same line:

```javascript
const puppeteer = require('puppeteer');
(async () => {
    // Add code here
})();
```

The required keyword will ensure that the Puppeteer library is available in the file. The rest of the lines are the placeholder where an anonymous, asynchronous function is being created and executed. For the next step, launch the browser. 

```javascript
const browser = await puppeteer.launch();
``` 

Note that by default, the browser is launched in the headless mode. If there is an explicit need for a user interface, the above line can be modified to include an object as a parameter. 

```javascript
const browser = await puppeteer.launch({headless:false}); // default is true
```

The next step would be to open a page:

```javascript
const page = await browser.newPage();
```

Now that a page or in other words, a tab, is available, any website can be loaded by simply calling the goto() function:

```javascript
await page.goto('https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=puppeteer-tutorial&groupid=877');
```

Once the page is loaded, the DOM elements, as well the rendered page is available. This can be verified by taking a quick screenshot:

```javascript
await page.screenshot({path: 'oxylabs_1080.png'})
```

This, however, will create only an 800×600 pixel image. The reason is that Puppeteer sets an initial page size to 800×600px. This can be changed by setting the viewport, before taking the screenshot.

```javascript
  await page.setViewport({
    width: 1920,
    height: 1080,
  });
```

Finally, remember to close the browser:

```javascript
await browser.close();
```

Putting it altogether, here is the complete script. 

```javascript
const puppeteer = require('puppeteer');
(async () => {
  const browser = await puppeteer.launch();
  const page = await browser.newPage();
  await page.setViewport({
    width: 1920,
    height: 1080,
  });
  await page.goto('https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=puppeteer-tutorial&groupid=877');
  await page.screenshot({path: 'oxylabs_1080.png'})
  await browser.close();
})();
```

Run this file from the terminal using this command: 

```node example1.js```

This should create a new file oxylabs_1080.png in the same directory.

**Bonus tip:** If you need a PDF, you can use the pdf() function:

```javascript
await page.pdf({path: 'oxylabs.pdf', format: 'A4'});
``` 

## Scraping an element from a page

Puppeteer loads the complete page in DOM. This means that we can extract any data from the page. The easiest way to do this is to use the function evaluate(). This allows to execute JavaScript functions like document.querySelector(). Consequently, it lets us extract any Element from the DOM.

To understand this, open [this link](https://en.wikipedia.org/wiki/Web_scraping) in your preferred browser. 

Once the page is loaded, right-click the heading of the page, and select Inspect. This should open developer tools with the Elements tab activated. Here it is visible that the page’s heading is in h1 element, with id and class both set to firstHeading.

Now, go to the Console tab in the developer toolbox and write in this line:

```javascript
document.querySelector('#firstHeading')
```

You will immediately see that our desired tag is extracted.

![ZmJiMWIyNzAtYTg1Zi00ZGE2LTg4MDYtMmFlZmE3YjgyOWFj_puppeteer-tutorial](https://user-images.githubusercontent.com/110830803/183444884-1ac40d44-158d-4967-95bf-b9a2f8f13807.jpg)


This returns one element from the page. For this particular element, all we need is text. Text can be easily extracted with this line of code:

```javascript
document.querySelector('#firstHeading').textContent
```

The text can now be returned using the return keyword. The next step is to surround this in the evaluate method. This will ensure that this querySelector can be run. 

```javascript
await page.evaluate(() => {
    return document.querySelector("#firstHeading").textContent;
});
```

The result of the evaluate() function can be stored in a variable to complete the functionality. Finally, do not forget to close the browser. Here is the complete script:

```javascript
const puppeteer = require("puppeteer");
 
(async () => {
  const browser = await puppeteer.launch();
  const page = await browser.newPage();
  await page.goto("https://en.wikipedia.org/wiki/Web_scraping");
 
  title = await page.evaluate(() => {
    return document.querySelector("#firstHeading").textContent.trim();
  });
  console.log(title);
  await browser.close();
})();
```

## Scraping multiple elements

Extracting multiple elements would involve three steps:

1. Use of querySelectorAll to get all elements matching the selector:

```javascript
headings_elements = document.querySelectorAll("h2 .mw-headline");
```

2. create an array, as heading_elements is of type NodeList. 

```javascript
headings_array = Array.from(headings_elements);
```

3. Call the map() function can be called to process each element in the array and return it.

```javascript
return headings_array.map(heading => heading.textContent);
```

This of course needs to be surrounded by page.evaluate() function. Putting everything together, this is the complete script. You can save this as wiki_toc.js:

```javascript
const puppeteer = require("puppeteer");
 
(async () => {
  const browser = await puppeteer.launch();
  const page = await browser.newPage();
  await page.goto("https://en.wikipedia.org/wiki/Web_scraping");
 
  headings = await page.evaluate(() => {
    headings_elements = document.querySelectorAll("h2 .mw-headline");
    headings_array = Array.from(headings_elements);
    return headings_array.map(heading => heading.textContent);
  });
  console.log(headings);
  await browser.close();
})();
```

This file can now be run from your terminal:

```node wiki_toc.js```

**Bonus tip:** Array.from() function can be supplied with a map function directly, without a separate call to map. Depending on the comfort level, the same code can thus be written as:

```javascript
headings = await page.evaluate(() => {
    return Array.from(document.querySelectorAll("h2 .mw-headline"),
      heading => heading.innerText.trim());
  });
```

## Scraping a hotel listing page

This section will explain how a typical listing page can be scraped to get a JSON object with all the required information. The concepts presented in this section will be applicable for any listing, whether it is an online store, a directory, or a hotel listing. 

The example that we will take is an Airbnb. Apply some filters so that you reach a page similar to the one in the screenprint. In this particular example, we will be scraping [this Airbnb page](https://www.airbnb.com/s/homes?refinement_paths%5B%5D=%2Fhomes&amp;search_type=section_navigation&amp;property_type_id%5B%5D=8) that lists 20 hotels. To scrape all 20 hotels, the first step is to identify the selector for each hotel section.

```javascript
root = Array.from(document.querySelectorAll("#FMP-target [itemprop='itemListElement']"));
```

This returns a NodeList of length 20 and stores in the variable root. Note that so far, text or any attribute has not been extracted. All we have is an array  of elements. This will be done in the map() function.

```javascript
hotels = root.map(hotel => ({ 
// code here
}));
```

The URL of the photo of the hotel can be extracted with a code like this:

```javascript
hotel.querySelector("img").getAttribute("src")
```

Getting the name of the hotel is a little trickier. The classes used on this page are some random words like _krjbj and _mvzr1f2. These class names appear to be generated dynamically and may change later on. It is better to have selectors which do not rely on these class names. 

The hotel name can be extracted by combining parentElement and nextElementSibling selectors:

```javascript
hotel.querySelector('ol').parentElement.nextElementSibling.textContent
```

The most important concept to understand here is that we are concatenating querySelectors. Effectively, the first hotel name is being extracted with this line of code:

```javascript
document.querySelectorAll("#FMP-target [itemprop='itemListElement']")[0].querySelector('ol').parentElement.nextElementSibling.textContent
```

![OWJiMjQ4OGItM2E4Yy00ZWFmLWE2NWItOTJlMmY1NDBkNjFm_puppeteer-tutorial2](https://user-images.githubusercontent.com/110830803/183445109-2d30173b-eb31-4f1b-8c60-a313ea7a9b1e.jpg)

Finally, we can create an object containing both of these values. The syntax to create an object is like this:

```javascript
Hotel = {
    Name: 'x',
    Photo: 'y'
}
```

Putting everything together, here is the final script. Save it as bnb.js.

```javascript
const puppeteer = require("puppeteer");
(async () => {
  let url = "https://www.airbnb.com/s/homes?refinement_paths%5B%5D=%2Fhomes&search_type=section_navigation&property_type_id%5B%5D=8";
  const browser = await puppeteer.launch(url);
  const page = await browser.newPage();
  await page.goto(url);
  data = await page.evaluate(() => {
    root = Array.from(document.querySelectorAll("#FMP-target [itemprop='itemListElement']"));
    hotels = root.map(hotel => ({
      Name: hotel.querySelector('ol').parentElement.nextElementSibling.textContent,
      Photo: hotel.querySelector("img").getAttribute("src")
    }));
    return hotels;
  });
  console.log(data);
  await browser.close();
})();
```

Run this file from the terminal using:

```node bnb.js```

You should be able to see a JSON object printed on the console. 

## Summary

To get more detailed information, take a look at the official [Puppeteer documentation](https://pptr.dev/).

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Headless browsing | Launching Chromium and loading a page with no visible window |
| Single element extraction | One value read with `page.$eval` and a CSS selector |
| Repeated elements | A loop over `page.$$` collecting every matching node on the page |
| Listing pages | A hotel listing reduced to structured rows of name, price and rating |
| Screenshots | A rendered page captured as an image, useful for checking what loaded |
| The Python route | The same scripts written with Pyppeteer, for teams not on Node.js |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=puppeteer-tutorial&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Puppeteer, Playwright or Selenium — which should I use?

All three drive a real browser. Puppeteer is the smallest and most direct if you are on Node.js and targeting Chromium. Playwright adds Firefox and WebKit plus a cleaner waiting model. Selenium is the oldest and has the widest language support. The scraping logic in this tutorial transfers between all three with small syntax changes.

### Can I use Puppeteer from Python?

Through Pyppeteer, an unofficial port that bundles its own Chromium and uses `asyncio`. The first section of this tutorial puts the JavaScript and Python versions of the same script side by side. For new Python projects, Playwright's official Python bindings are the better-maintained option.

### How do I run Puppeteer through a proxy?

Pass `--proxy-server=host:port` in the `args` array when launching, then call `page.authenticate()` with the username and password. [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=puppeteer-tutorial&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=puppeteer-tutorial&groupid=877) both work this way; the [proxy integration guide](https://github.com/oxylabs/puppeteer-proxy-integration-js) has a complete example.

### Why is my Puppeteer scraper slow?

Usually because every run starts a fresh browser and loads every asset. Reuse one browser instance across pages, keep it headless, and intercept requests to drop images, fonts and analytics scripts you never read. Waiting on a specific selector rather than on `networkidle` also cuts several seconds per page.

### When is a headless browser the wrong tool?

When the data is already in the HTML the server sends. A browser costs memory and seconds per page, so for server-rendered pages a plain HTTP request plus a parser is far cheaper. [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=puppeteer-tutorial&groupid=877) is the middle ground: it renders JavaScript where a page needs it and returns finished HTML or parsed JSON, without you running browsers yourself.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=puppeteer-tutorial&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=puppeteer-tutorial&groupid=877)
- [Puppeteer proxy integration](https://github.com/oxylabs/puppeteer-proxy-integration-js) — routing Puppeteer traffic through a proxy
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=puppeteer-tutorial&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=puppeteer-tutorial&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=puppeteer-tutorial&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=puppeteer-tutorial&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
