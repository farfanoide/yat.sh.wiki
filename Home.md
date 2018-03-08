Welcome to the yat.sh wiki!

Here we can share your the experience.

## Using yat.sh as a service

Using yat.sh as a service would assist you to setup your playing/working environments.

My reason for this is Emacs daemon, I have a couple of plugins and that takes ~5 seconds to the daemon to get ready. So I want all of this before I sit to work.

If you want to use this you could setup the template service using: (wait for the pull request #7)

```yat.sh service```

Here is the code that it will execute

```
_systemd=~/.config/systemd/user/
mkdir -p ${_systemd}
cp ./init/yat@.service ${_systemd}/
```


This will copy the template to your systemd instance, so now you can start a new session called 'local' like this: (wait for the pull request #8)

```systemctl --user start yat@local.service```

If you like it and you want to have it since machine power on you can enable it as a service:

```systemctl --user enable yat@local.service```


You could also use stop, and disable to do the opposite of the previous instructions.

*Please notice* that the session should exist before to start the service, you could create a session to use emacsd as example with:
(wait for the pull request #9)

```ys new local -e emacsd```
