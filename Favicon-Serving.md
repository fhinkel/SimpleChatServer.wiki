# Plain

## Quellen
* https://gist.github.com/kentbrew/763822
* http://stackoverflow.com/questions/5823722/how-to-serve-an-image-using-nodejs

## Snippet
```javascript

var fs = require('fs'), http = require('http');

http.createServer(function (req, res) {

   if (req.url === '/favicon.ico') {
        var img = fs.readFileSync('../images/favicon.ico');   //read file from local directory
        res.writeHead(200, {'Content-Type': 'image/x-icon'}); //write header file
        res.end(img, 'binary');  //send image as response
    }
}).listen(1337, '127.0.0.1');
```

# Mit Express