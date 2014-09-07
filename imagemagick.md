sous windows:


`C:\Users\berthsa\Desktop\Photos> FOR %a in (*.jpg) DO convert %a -resiz`
`e 800x600 -interlace plane "output/%a"`

sous linux:

mogrify -quality 80% *.jpg