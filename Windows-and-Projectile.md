One of the common windows user complaints with projectile is that building the index is quite expensive.

I am a fan of everything search by [voidtools](https://www.voidtools.com/) If you install the everything search GUI and git for windows (you need git for tr.exe) then pull down the es.exe command line tool for everything search as well.
I found that overriding projectile-get-ext-command like so works really really well! Searches are blazingly fast.

    (setq projectile-indexing-method 'alien)

and then turning off caching:

    (setq projectile-enable-caching nil)

Here is the override I am using:


    (defun projectile-get-ext-command() ""
         (concat "<PATHTOEVERYTHINGSEARCH>\\es.exe -r " 
            (concat (replace-regexp-in-string "/" "\\\\" default-directory t t) 
            ".+[^\\\\]\\.[^\\\\]+$ | tr '\\n' '\\0'"))
         )
