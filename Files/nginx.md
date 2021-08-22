```nginx
location /qleader-static/ {
  proxy_pass         http://qleader-static:80/;
}

location /qleader/ {
  proxy_pass         http://qleader-web:8000/qleader/;
  proxy_set_header   Host $host;
  proxy_set_header   X-Real-IP $remote_addr;
  proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
  proxy_set_header   X-Forwarded-Host $server_name;
  proxy_set_header   X-Forwarded-Proto $scheme;
  proxy_set_header   SCRIPT_NAME /qleader;
}
```
