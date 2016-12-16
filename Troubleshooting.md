Typically, Dagda works fine, but some scenarios can cause problems. So here are some quick solutions to help get back on track.

## 1. Avoid Syslog as your Docker Logging Driver 

When Syslog is your Docker Logging Driver, the error you get might be like this:
```
    Traceback (most recent call last):
      File "/usr/lib/python3.4/site-packages/docker/client.py", line 170, in _raise_for_status
        response.raise_for_status()
      File "/usr/lib/python3.4/site-packages/requests/models.py", line 862, in raise_for_status
        raise HTTPError(http_error_msg, response=self)
    requests.exceptions.HTTPError: 500 Server Error: Internal Server Error for url: http+docker://localunixsocket/v1.24/containers/4acdb7a21ee62e7018265c0b7a2aeb116d60a47f49097068636618e6ffdbb776/logs?tail=all&follow=1&timestamps=0&stdout=1&stderr=0

    During handling of the above exception, another exception occurred:

    Traceback (most recent call last):
      File "check_docker.py", line 25, in <module>
        main(CheckDockerCLIParser())
      File "check_docker.py", line 14, in main
        parsed_args.get_container_id())
      File "/home/egrande/workspace/github/dagda/dagda/analysis/analyzer.py", line 28, in evaluate_image
        dependencies = dep_info_extractor.get_dependencies_from_docker_image(self.dockerDriver, image_name)
      File "/home/egrande/workspace/github/dagda/dagda/analysis/static/dependencies/dep_info_extractor.py", line 27, in get_dependencies_from_docker_image
        raw_info = docker_driver.docker_logs(container_id, True, False, True)
      File "/home/egrande/workspace/github/dagda/dagda/driver/docker_driver.py", line 25, in docker_logs
        return (self.cli.logs(container=container_id, stdout=show_stdout, stderr=show_stderr, follow=follow))\
      File "/usr/lib/python3.4/site-packages/docker/utils/decorators.py", line 21, in wrapped
        return f(self, resource_id, *args, **kwargs)
      File "/usr/lib/python3.4/site-packages/docker/api/container.py", line 240, in logs
        return self._get_result(container, stream, res)
      File "/usr/lib/python3.4/site-packages/docker/client.py", line 358, in _get_result
        return self._get_result_tty(stream, res, cont['Config']['Tty'])
      File "/usr/lib/python3.4/site-packages/docker/client.py", line 372, in _get_result_tty
        self._raise_for_status(res)
      File "/usr/lib/python3.4/site-packages/docker/client.py", line 174, in _raise_for_status
        raise errors.APIError(e, response, explanation=explanation)
    docker.errors.APIError: 500 Server Error: Internal Server Error ("b'{"message":"configured logging reader does not support reading"}'")
```

The [Docker-py](https://github.com/docker/docker-py) `.logs()` function raises this error if your `dockerd` log driver was set to `syslog`.

For fixing this issue, you must set your `dockerd` log driver like `--log-driver=json-file` or like `--log-driver=journald`.

