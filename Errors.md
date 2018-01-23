<pre>
Why do I receive a “Invalid SSL Cert” error?
$ cf api api.local.pcfdev.io
Setting api endpoint to api.local.pcfdev.io...
FAILED
Invalid SSL Cert for api.local.pcfdev.io
TIP: Use 'cf api --skip-ssl-validation' to continue with an insecure API endpoint
PCF Dev comes with a self-signed SSL certificate for its API. The self-signed SSL certificate causes an Invalid SSL Cert error when using the cf CLI. To avoid the error, use the --skip-ssl-validation option.

----------------------------------------
