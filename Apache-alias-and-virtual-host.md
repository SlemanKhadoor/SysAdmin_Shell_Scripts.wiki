# alias
`Alias /media/ /home/sleman/media/
Alias /apps/ /home/sleman/apps/

<Directory /home/sleman/media>
    AllowOverride None
    Require all granted
</Directory>

<Directory /home/sleman/apps>
    AllowOverride None
    Require all granted
</Directory>
`