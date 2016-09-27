Everything you need is supplied by node's standard library:

    const fs = require('fs');
    const zlib = require('zlib');
    const readline = require('readline');

    const gzFileInput = fs.createReadStream('syslog.5.gz');
    const gunzip = zlib.createGunzip();

    let lineCount = 0;

    readline.createInterface({
        input: gunzip,
    }).on('line', line => {
        lineCount++;
    }).on('close', () => {
        console.log({lineCount});
    });

    gzFileInput.on('data', function(data) {
        gunzip.write(data);
    });
    gzFileInput.on('end', function() {
        gunzip.end();
    });
