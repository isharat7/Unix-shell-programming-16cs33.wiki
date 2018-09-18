COMMAND : efibootmgr 
OPTIONS : 

1) -c
    -c|--create
  Create new variable bootnum and add to bootorder. 
2) -d
  -d|--disk DISK
     The disk containing the loader  (defaults to /dev/sda)

3) -i 
   -i|--iface NAME
   Create a netboot entry for named interface. 

4) -l 
   -l|--loader NAME
   Specify a loader  (defaults to \\elilo.efi). 

5) -L 
     -L|--label LABEL 
    Boot manager display label  (defaults to "LINUX "). 