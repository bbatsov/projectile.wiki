This code tells projectile to open Magit's status buffer when you switch projects:

```
(setq projectile-switch-project-action
      (lambda () "Open magit at the root of the project."
        (magit-status (projectile-project-root))))
```
