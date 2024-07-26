Welcome to the org-web-track wiki!

# Selector examples

This section showcases selectors for
`org-web-track-selectors-alist`{.verbatim}, as well as an Org Mode
entry.

## YouTube

-   The number of subscribers for YouTube channels entry:

    ``` org
    * my YouTube subscribers
    :PROPERTIES:
    :TRACK_URL: https://www.googleapis.com/youtube/v3/channels?part=statistics&id=<channel-id>&key=<api-key>
    :END:
    ```

    selector:

    ``` {.commonlisp org-language="emacs-lisp"}
    (setq org-web-track-selectors-alist
          `((,(regexp-quote "www.googleapis.com/youtube/v3/channels")
             (lambda (json)
               (assoc-default 'subscriberCount
                              (assoc-default 'statistics (aref (cdr (assoc 'items json))
                                                               0)))))))
    ```
