# How to improve web performance
Websites nowadays are full with images, animations and other fancy stuff to make the site look incredible. But all these enhancements can make your website really slow. In this article I will tell how you can keep your website fast.

## What is web performance?
Web performance is the speed in which web pages are downloaded and displayed on the user's web browser. Many features can impact the performance including latency, application size, the number of DOM nodes, the number of resource requests made, JavaScript performance, CPU load, and more.

## Why is performance important?
Research has shown that a user only has about 0.3 to 3 seconds before he loses focus. When your site takes longer than that to display important information, the user will lose focus and most likely close the browser window. Websites that are faster will have lower bounce rates, higher conversion rates, higher ranking in organic search, and they will have an overall better user experience.

## How to test your site's performance?
The way I always measure the performance of a site is with the lighthouse tool which can be found in the developers tool tab. 

![Schermafbeelding 2022-06-19 om 16 08 50](https://user-images.githubusercontent.com/66092262/174485215-94147877-de6c-40ad-a66f-d1e47bd0e1e4.png)

As you can see, lighthouse will give you the metrics of the performance of your site. It will also give you suggestions on how to imrove your site's performance.

![Schermafbeelding 2022-06-19 om 16 11 33](https://user-images.githubusercontent.com/66092262/174485319-f3c6e961-1f16-4796-9dbb-2061cd38b624.png)


## Best practices in web performance
Now that we know what web performance is and why it is important. We will look in to some best practices to improve web performance on your site.

### Reduce HTTP requests
First step should be to prevent requests that are simply unnecessary. You should remove any unnecessary images, JavaScript files, stylesheets, fonts, etc. When using a CMS like WordPress you should remove any unnecessary plugins as they often load addition files on each page.

You should also look into compressing your CSS and JavaScript files. Optimized websites often load all the required CSS and JavaScript files in a single request for each.

### Optimize image sizes
You probably want to show images with the highest resolutions so they are displayed well on retina displays. But if your users are not using a display which can only render low resolutions, than this is a waste of bandwith. 

When the images are not compressed, or if you use too high of a resolution it will slow down your website's performance. Some tools to compress your images are:

* Adobe Photoshop
* GIFsicle
* tinyPNG
* Paint.NET
* JPEG Mini

Make sure that you use the correct file type. Use JPEG for images with lots of colors, and use PNG for simple graphics.

### Write mobile-first code
When coding your site, it's better to write your code for mobile first. Then adjusting the website for desktop devices would be a more straightforward process. We can use progressive enhancement to improve the exprience for devices with more power.

### Caching
The first time a user loads a website, it could take a while to load the site when using caching. But after the first visit, data has been stored in the cache and this data will now be rendered so much quicker the next time the user will visit the site.

## Conclussion
It can be challenging to improve the performance of your website, especially with the great differences in devices, connectivity, browsers, and operating system, but it will be worth it. Great performance means a happy user, and a happy user most probably means more users.

## Sources 
* Hadžić, A. (2022, 17 mei). 14 Website Speed Optimization Tips: Techniques to Improve Performance and User Experience. Sematext. Geraadpleegd op 17 juni 2022, van https://sematext.com/blog/improve-website-performance/#toc-best-practices-to-speed-up-your-website-4
* What is web performance? - Learn web development | MDN. (2022, 14 maart). MDN. Geraadpleegd op 17 juni 2022, van https://developer.mozilla.org/en-US/docs/Learn/Performance/What_is_web_performance
* Wikipedia contributors. (2022a, mei 17). Web performance. Wikipedia. Geraadpleegd op 17 juni 2022, van https://en.wikipedia.org/wiki/Web_performance