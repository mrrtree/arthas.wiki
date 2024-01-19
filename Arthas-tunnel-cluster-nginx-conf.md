        location /ws {
            set $target '127.0.0.1';

            access_by_lua_block {
                if ngx.var.arg_id then
                    local findHostUrl = "/api/cluster/findHost?agentId=" .. ngx.var.arg_id
                    local res = ngx.location.capture(findHostUrl)
                    if res.status == 200 and res.body and res.body ~= "" then
                        ngx.var.target = res.body
                    end
                end
            }
            proxy_pass http://$target:17777;
            proxy_read_timeout 300s;
            proxy_send_timeout 300s;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Real-Port $remote_port;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
        }