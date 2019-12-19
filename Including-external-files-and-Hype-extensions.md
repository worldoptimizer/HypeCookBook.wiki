This is an overview on ways to include external files (JavaScript, CSS etc.) and [[Hype extensions]] into your Hype project.

Using code from GitHub with jsDelivr
--

Using jsDelivr's global Content Delivery Network (CDN) has some benefits. It is the current delivery network of choice used by Tumult Hype to deliver the [[Hype Runtime]] when using the CDN option in [[extend export]].

### Benefits

* delivery speed and load balancing across mirror site around the globe

### Drawbacks

* external server dependency (although in most cases a CDN beats a personal hosting provider)

### Example

Include the following HTML into your [[Head HTML]] to use the Hype Extension [Hype MissingSelectors](https://github.com/worldoptimizer/HypeMissingSelectors/) 

<sub>HTML</sub>

```html
<script src="https://cdn.jsdelivr.net/gh/worldoptimizer/HypeMissingSelectors/HypeMissingSelectors.min.js"></script>
```

Optionally you can also use an SRI version or specific releases. Read more about that on the JsDelivr landing page for the extension https://www.jsdelivr.com/package/gh/worldoptimizer/HypeMissingSelectors