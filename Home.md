Welcome to the org-web-track wiki!

# Selector examples

This section showcases selectors for
`org-web-track-selectors-alist`{.verbatim}, as well as a sample tracking
item.

-   The number of subscribers for YouTube channels

``` {.commonlisp org-language="emacs-lisp"}
(setq org-web-track-selectors-alist
      `((,(regexp-quote "www.googleapis.com/youtube/v3/channels")
         (lambda (json)
           (assoc-default 'subscriberCount
                          (assoc-default 'statistics (aref (cdr (assoc 'items json))
                                                           0)))))))
```
