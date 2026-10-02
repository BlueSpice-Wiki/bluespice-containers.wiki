Ensure you have Docker installed, and in your PHPStorm settings, set the port you want PHPStorm to listen for Xdebug connections on. In my case, it's `9003`.

<img width="900" height="600" alt="Screenshot 2026-10-02 at 12 32 37 PM" src="https://github.com/user-attachments/assets/e4da48a3-2873-4bae-a510-5a9af0e59b78" />

NOTE: Other configurations (check boxes) in the picture above should be check/unchecked as needed by your environment.

***

Set up PHPStorm to talk to a named PHP server, with a configured `HOST` and `PORT`, and with Xdebug as the debugger of choice. In addition, you can set up path mappings as needed.

<img width="900" height="600" alt="Screenshot 2026-10-02 at 12 33 11 PM" src="https://github.com/user-attachments/assets/32a8033e-efa6-49ea-bca7-93b298e99526" />

***

Next, set up a remote interpreter for PHP and Composer (usually in the web container of BlueSpice) so that PHPStorm can talk to the correct PHP interpreter during web requests. This step requires that the docker stack of BlueSpice has already been built and the docker containers running so you can select the correct on from the list of running containers.

<img width="900" height="600" alt="Screenshot 2026-10-02 at 12 33 34 PM" src="https://github.com/user-attachments/assets/4999609c-7f95-4073-95bc-c802ab962808" />

***

In addition to the above configurations, apply some Docker Compose overrides in the `docker-compose.override.yml` file in the appropriate schema sections.

```
configs:
  50_xdebug_ini:
    content: |
      ;;; Xdebug configs (uncomment the next line to enable)
      zend_extension=xdebug
      xdebug.mode=debug
      ;;; Be careful when using profile mode, as it generates
      ;;; many /tmp/cachegrind.out.xxx files endlessly
      xdebug.start_with_request=yes
      xdebug.log=/data/bluespice/logs/xdebug.log
      xdebug.log_level=0
      xdebug.output_dir=/data/bluespice/cache
      ;;; Xdebug client (e.g a component of your IDE)
      xdebug.client_host=host.docker.internal
      xdebug.idekey=PHPSTORM
      xdebug.client_port=9003
```

```
  environment:
    ...
    PHP_IDE_CONFIG: "serverName=docker"
```

NOTE: The `PHP_IDE_CONFIG` server name must match the PHP server setup above. In my case, it's `docker` so I'm referencing it here.