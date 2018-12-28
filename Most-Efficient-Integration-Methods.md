Take all the load, processing and memory off of NodeJS.  The libmaxmind C program does all the heavy lifting in the background.  Node will now get the output directly from the lightning quick console.  No more waiting for the database to load each time you run your app, it's now always running, uninterrupted.  Also, run the console lookup process just once for each user and save the details in a session variable.

Install libmaxmind binary
--------------------------------------------------------------------------
https://github.com/maxmind/libmaxminddb

```
sudo add-apt-repository ppa:maxmind/ppa
$ sudo apt update
$ sudo apt install libmaxminddb0 libmaxminddb-dev mmdb-bin
```

app.js (include middleware)
---------------------------------------------------------------------------
```
app.use((req, res, next) => {
    if(!req.session)
      return next(new Error('err'))
    req.session.ip = req.headers['x-real-ip'] // behind NGINX proxy
    require(require('path').join(__dirname, 'maxmind-lib.js'))(req.session.ip, city => {
      if(req.session.maxmind)
        return next()
      req.session.maxmind = 1
      if(!city)
        return next()
      // console.log(JSON.stringify(city, null, 4))
      if(!city.country) {
        res.status(500).send('United States and Canada only').end()
        return
      }
      if(!['US', 'CA'].includes(city.country)) {
        res.status(500).send('United States and Canada only').end()
        return
      }
      req.session.country = city.country
      if(city.name)
        req.session.city = city.name
      if(city.state)
        req.session.state = city.state
      if(city.postal)
        req.session.zip = city.postal
      if(city.latitude)
        req.session.latitude = city.latitude
      if(city.longitude)
        req.session.longitude = city.longitude
      if(city.name && city.state)
        req.session.search_query = city.name + ', ' + city.state
      showVisitor()
      next()
    })
})
```

maxmind-lib.js
----------------------------------------------------------------------------
```
module.exports = function(ip, cb) {
	var IP_REGEXP = /^(([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])\.){3}([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])$|^(([a-zA-Z]|[a-zA-Z][a-zA-Z0-9\-]*[a-zA-Z0-9])\.)*([A-Za-z]|[A-Za-z][A-Za-z0-9\-]*[A-Za-z0-9])$|^\s*((([0-9A-Fa-f]{1,4}:){7}([0-9A-Fa-f]{1,4}|:))|(([0-9A-Fa-f]{1,4}:){6}(:[0-9A-Fa-f]{1,4}|((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3})|:))|(([0-9A-Fa-f]{1,4}:){5}(((:[0-9A-Fa-f]{1,4}){1,2})|:((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3})|:))|(([0-9A-Fa-f]{1,4}:){4}(((:[0-9A-Fa-f]{1,4}){1,3})|((:[0-9A-Fa-f]{1,4})?:((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}))|:))|(([0-9A-Fa-f]{1,4}:){3}(((:[0-9A-Fa-f]{1,4}){1,4})|((:[0-9A-Fa-f]{1,4}){0,2}:((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}))|:))|(([0-9A-Fa-f]{1,4}:){2}(((:[0-9A-Fa-f]{1,4}){1,5})|((:[0-9A-Fa-f]{1,4}){0,3}:((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}))|:))|(([0-9A-Fa-f]{1,4}:){1}(((:[0-9A-Fa-f]{1,4}){1,6})|((:[0-9A-Fa-f]{1,4}){0,4}:((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}))|:))|(:(((:[0-9A-Fa-f]{1,4}){1,7})|((:[0-9A-Fa-f]{1,4}){0,5}:((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}))|:)))(%.+)?\s*$/;
	if(!IP_REGEXP.test(ip)) {
		console.log('BAD IP!')
		return cb(false)
	}
	const execSync = require('child_process').execSync
	var out = execSync('/usr/bin/mmdblookup --file ' + require('path').join('node_modules/geolite2/dbs/', 'GeoLite2-City.mmdb') + ' --ip ' + ip,  [])
	out = out.toString()
	out = out.replace(/(<([^>]+)>)/ig, ',')   // remove all tags (later - only remove tags that are outside of double quotes!)
 	out = out.replace(/\,(?!\s*?[\{\[\"\'\w])/g, '') // remove all trailing commas
	// console.log(out)
	const geo_keys = require('dirty-json').parse(out)
	var city = {}
	city.name = geo_keys.city ? geo_keys.city.names.en : undefined
	city.state = geo_keys.subdivisions ? geo_keys.subdivisions[0].iso_code : undefined
	city.postal = geo_keys.postal ? geo_keys.postal.code : undefined
	city.country = geo_keys.country ? geo_keys.country.iso_code : undefined
	city.latitude = geo_keys.location ? geo_keys.location.latitude : undefined
	city.longitude = geo_keys.location ? geo_keys.location.longitude : undefined	
	// console.log(JSON.stringify(city, null, 4))
	cb(city)
}
```