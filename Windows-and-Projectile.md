One of the common windows user complaints with projectile is that building the index is quite expensive.
I am a fan of everything search by voidtools. If you install everything search and git then pull down the command line tool for everything search as well.
I found that overriding projectile-get-ext-command like so works really really well!

    (setq projectile-indexing-method 'alien)

and then turning off caching:

    (setq projectile-enable-caching nil)

Here is the override I am using:


`
    (defun projectile-get-ext-command() ""
         (concat "<PATHTOEVERYTHINGSEARCH>\\es.exe -r " 
            (concat (replace-regexp-in-string "/" "\\\\" default-directory t t) 
            ".+[^\\\\]\\.[^\\\\]+$ | tr '\\n' '\\0'"))
         )
`