# XTerm implementation test

```
perl -W -MGetopt::EX::termcolor::XTerm=test -e test
```

## XTerm
### XTerm(326)
```
$ echo $TERM
xterm
$ perl perl5/lib/perl5/Getopt/EX/termcolor/XTerm.pm 
     text_foreground: [ { 'max' => 65535 }, 0, 0, 0 ]
     text_background: [ { 'max' => 65535 }, 65535, 65535, 65535 ]
         text_cursor: [ { 'max' => 65535 }, 0, 0, 0 ]
    mouse_foreground: [ { 'max' => 65535 }, 0, 0, 0 ]
    mouse_background: [ { 'max' => 65535 }, 65535, 65535, 65535 ]
Tektronix_foreground: [ { 'max' => 65535 }, 0, 0, 0 ]
Tektronix_background: [ { 'max' => 65535 }, 65535, 65535, 65535 ]
highlight_background: [ { 'max' => 65535 }, 0, 0, 0 ]
    Tektronix_cursor: [ { 'max' => 65535 }, 0, 0, 0 ]
highlight_foreground: [ { 'max' => 65535 }, 65535, 65535, 65535 ]
```

## Apple_Terminal
### Version 2.10 (433)
```
$ perl -W -MGetopt::EX::termcolor::XTerm=test -e test
     text_foreground: [ { 'max' => 65535 }, 0, 0, 0 ]
     text_background: [ { 'max' => 65535 }, 65535, 65535, 65535 ]
         text_cursor: [ { 'max' => 65535 }, 37506, 37506, 37506 ]
    mouse_foreground: [ { 'max' => 65535 }, 0, 0, 0 ]
    mouse_background: [ { 'max' => 65535 }, 65535, 65535, 65535 ]
Tektronix_foreground: [ { 'max' => 65535 }, 0, 0, 0 ]
Tektronix_background: [ { 'max' => 65535 }, 65535, 65535, 65535 ]
highlight_background: [ { 'max' => 65535 }, 46003, 55255, 65535 ]
    Tektronix_cursor: [ { 'max' => 65535 }, 0, 0, 0 ]
highlight_foreground: [ { 'max' => 65535 }, 0, 0, 0 ]
```

## iTerm2
### Build 3.3.9
```
$ perl -W -MGetopt::EX::termcolor::XTerm=test -E test
     text_foreground: [ 199, 199, 199 ]
     text_background: [ 0, 0, 0 ]
         text_cursor: n/a
    mouse_foreground: n/a
    mouse_background: n/a
Tektronix_foreground: n/a
Tektronix_background: n/a
highlight_background: n/a
    Tektronix_cursor: n/a
highlight_foreground: n/a
```

## mintty
### 2.7.9
```
$ perl lib/Getopt/EX/termcolor/XTerm.pm
     text_foreground: [ { 'max' => 65535 }, 0, 0, 0 ]
     text_background: [ { 'max' => 65535 }, 65535, 65535, 65535 ]
         text_cursor: [ { 'max' => 65535 }, 49087, 49087, 49087 ]
    mouse_foreground: n/a
    mouse_background: n/a
Tektronix_foreground: n/a
Tektronix_background: n/a
highlight_background: n/a
    Tektronix_cursor: n/a
highlight_foreground: n/a
```


## TeraTerm
### Version 4.93 (SVN# 6549)
### Version 4.105 (SVN# 8433)
```
$ echo $TERM
xterm
$ perl perl5/lib/perl5/Getopt/EX/termcolor/XTerm.pm
     text_foreground: [ { 'max' => 65535 }, 65535, 65535, 65535 ]
     text_background: [ { 'max' => 65535 }, 0, 0, 0 ]
         text_cursor: n/a
    mouse_foreground: n/a
    mouse_background: n/a
Tektronix_foreground: [ { 'max' => 65535 }, 0, 0, 0 ]
Tektronix_background: [ { 'max' => 65535 }, 65535, 65535, 65535 ]
highlight_background: n/a
    Tektronix_cursor: n/a
highlight_foreground: n/a
```

## PuTTY
### Release 0.68
```
$ perl -MGetopt::EX::termcolor::XTerm=test -e test
     text_foreground: n/a
     text_background: n/a
         text_cursor: n/a
    mouse_foreground: n/a
    mouse_background: n/a
Tektronix_foreground: n/a
Tektronix_background: n/a
highlight_background: n/a
    Tektronix_cursor: n/a
highlight_foreground: n/a
```

## Windows10 PowerShell
### unknown
```
$ perl -WMGetopt::EX::termcolor::XTerm=test -e test
     text_foreground: n/a
     text_background: n/a
         text_cursor: n/a
    mouse_foreground: n/a
    mouse_background: n/a
Tektronix_foreground: n/a
Tektronix_background: n/a
highlight_background: n/a
    Tektronix_cursor: n/a
highlight_foreground: n/a
```

## Windows Terminal
### Version: 0.10.781.0
```
$ perl -WMGetopt::EX::termcolor::XTerm=test -e test
     text_foreground: n/a
     text_background: n/a
         text_cursor: n/a
    mouse_foreground: n/a
    mouse_background: n/a
Tektronix_foreground: n/a
Tektronix_background: n/a
highlight_background: n/a
    Tektronix_cursor: n/a
highlight_foreground: n/a
```

## Windows10 cmd.exe
### unknown
```
$ perl Getopt/EX/termcolor/XTerm.pm
     text_foreground: n/a
     text_background: n/a
         text_cursor: n/a
    mouse_foreground: n/a
    mouse_background: n/a
Tektronix_foreground: n/a
Tektronix_background: n/a
highlight_background: n/a
    Tektronix_cursor: n/a
highlight_foreground: n/a
```
