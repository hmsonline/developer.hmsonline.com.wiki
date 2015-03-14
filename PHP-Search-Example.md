```php
    #!/usr/bin/php -q
    <?php
    $key = '<CHANGE ME>';
    $secret = '<CHANGE ME>';
    $timestamp = time() * 1000;
    $context_path = '/v1/search/masterfile?timestamp=' . $timestamp . '&key=' . $key;
    $url = 'https://api.hmsonline.com/' . $context_path;

    // generate signature
    $secret_bytes = base64_decode($secret);
    $sig_hash = hash_hmac('sha1', $context_path, $secret_bytes, true);
    $signature = base64_encode($sig_hash);

    // add signature to URL
    $url .= '&signature=' . $signature;

    echo 'key = [' . $key . "]\n";
    echo 'secret = [' . $secret . "]\n";
    echo 'context_path = [' . $context_path . "]\n";
    echo 'timestamp = [' . $timestamp . "]\n";
    echo 'signature = [' . $signature . "]\n";
    echo htmlspecialchars($url) . "\n";
    ?>
```