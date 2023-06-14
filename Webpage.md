The Manaha Minecraft server has a _really_ naff webpage.  I am not a web designer:  
|<img width="637" alt="screen shot of a boring webpage" src="https://github.com/forquare/Manaha-Minder/assets/4102100/44934db8-00f8-4fbf-84b1-4adebc62d032">|
|-|

As you can see from the screenshot above, there are some links to some useful Manaha community pages, as well as some common Minecraft resources.  There there is a "lovely" table showing when I was last online.

At the bottom of the page is the calculation of how long everyone has been online for:  
|<img width="268" alt="another screen shot" src="https://github.com/forquare/Manaha-Minder/assets/4102100/d8663822-3a33-497f-9799-011f37a55f68">|
|-|

The table of player statuses is created using the following bit of config (as shown in the README):
```yaml
activity:
  # If this is set to false then all other activity operations are disabled
  log_activity: true
  
  # The path to the activity log file
  # Manaha Minder will log each user logging on and off here
  log: /home/manaha-minecrafter/var/activity.txt
  
  # Enable generating a status page for the website
  generate_status: true
  
  # Where the status page should be outputted to
  status: /var/www/html/players.html
```

The player activity is created using the following bit of config (as shown in the README):
```yaml
activity:
  # If this is set to false then all other activity operations are disabled
  log_activity: true
  
  # The path to the activity log file
  # Manaha Minder will log each user logging on and off here
  log: /home/manaha-minecrafter/var/activity.txt
  
  # Enable calculating the amount of time each player has been online and outputting it to a file
  generate_output: true
  
  # Where the activity calculations should be outputted to
  output: /var/www/html/activity.txt
```

In my index page (`/var/www/html/index.html`), I then include these files using some jquery:

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
	"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
	<script src="jquery-3.7.0.min.js"></script>
	<script>
	$(function(){
		$("#activity").load("activity.txt");
		$("#status").load("players.html");
	});
	</script>
</head>

<body>
<h1>Welcome!</h1>

<h2>Player Activity</h2>
<p>Please note that all times are GMT</p>
<table id="status" border='1' bgcolor='DimGrey' cellpadding='5'></table>

<h2>Activity 30/10/2013</h2>
<pre>
<div id="activity"></div>
</pre>

</body>
</html>
```

