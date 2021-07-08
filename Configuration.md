### Configuration
First of all, rename `config.js.sample` to `config.js`.
Then edit the file according to this descriptions:
```
exports.plesk_host = {                                                        // If you don't provide, you will be prompted!
    hostname: 'my.host.com',                                                  // Hostname/ip of plesk server
    login_data: {                                                             
        user: 'username',                                                     // Administrator username of plesk server
        password: 'password'                                                  // Administrator password of plesk server
    }
};

exports.whitelisted_urls = [                                                  // List of domains in the plesk server which shouldn't be checked
    'site1.com',
    'site2.com'
];

exports.debug = false;                                                        // Debug mode for additional information
```