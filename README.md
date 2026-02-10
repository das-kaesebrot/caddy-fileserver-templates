# caddy-fileserver-templates

A collection of fileserver templates for caddy to emulate other web server's directory listings.

Templates:
- [x] NGINX
- [ ] NGINX fancyindex
- [ ] Apache httpd
- [ ] Microsoft IIS

Use the templates with the [`file_server`](https://caddyserver.com/docs/caddyfile/directives/file_server) directive.

```caddy
www.example.com {
	file_server {
		browse /path/to/your/template.html
	}
	root * /var/www/html
}
```

## NGINX

Located at the `nginx` subfolder.

![](resources/nginx.png)
