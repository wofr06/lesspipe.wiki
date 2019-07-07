To use [lesspipe.sh](https://github.com/wofr06/lesspipe) a universal terminal reader for any file format in [mutt](http://mutt.org)`, add
  ```
  autoview text/* application/* image/* audio/* video/*
  ```
  to your `.muttrc` and
  ```
  text/*;                           LESSQUIET=1 lesspipe.sh '%s'; copiousoutput
  application/*;                    LESSQUIET=1 lesspipe.sh '%s'; copiousoutput
  image/*;                          LESSQUIET=1 lesspipe.sh '%s'; copiousoutput
  audio/*;                          LESSQUIET=1 lesspipe.sh '%s'; copiousoutput
  video/*;                          LESSQUIET=1 lesspipe.sh '%s'; copiousoutput
  ```
  to the file given by the value of `mailcap_path` in  `~/.muttrc`.