## User requirements
* As a visitor, I see header containing logo and navigation to every page
* As a visitor, I see upcoming holiday section on the home page
* As a visitor, I can access a public list of annual holidays per month on a dedicated page

## Product requirements
#### Non-functional requirements
* Google Page speed insights performance score within 90-100(Green) for mobile and desktop
* [Web components](https://developer.mozilla.org/en-US/docs/Web/Web_Components) are used to develop the UI
* [Astro JS](https://docs.astro.build/en/guides/deploy/github/) will build the application to static site
* CI/CD - Any changes to the main code-base trigger automated build and deploy process

#### Functional requirements - stories
* The application must show header containing logo and navigation to every page
* The application must show upcoming holiday section on the home page by fetching and filtering the data from Google calendar
* The application must show public list of annual holidays per month on a dedicated page by fetching the data from Google calendar
* The application should display days off suggestions for months that have public holidays (similar functionality as in http://xn--b1aekbb1acci5f.com/pochivnidni2023.html)