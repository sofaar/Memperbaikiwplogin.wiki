This Really Worked for me in AWS, Amazon Linux 2

WordPress LAMP + Wordpress

Added this Code at the top of the wp-config.php:

<?php
define('FORCE_SSL_ADMIN', true);
if ($_SERVER['HTTP_X_FORWARDED_PROTO'] == 'https')
    $_SERVER['HTTPS']='on';