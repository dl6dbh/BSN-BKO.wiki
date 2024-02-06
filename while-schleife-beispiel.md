#!/bin/bash
echo "breite angeben"
read a
echo "höhe angeben"
read b
i=0
z=0
while [ "$z" -lt "$a" ]
do  
    ((z++))  
echo -n "*"

done

while [ "$z" -lt "$b" ]
do 
	((i++)) 
printf  "*"

done
exit 0