# format csv file

```SHELL
#! /bin/csh -f
echo "TABLE,ACCESS,TASK"> ../data/out.txt
set datA = `awk -F':' '{print $2 "," $1}' ../data/access.txt`
set datB = `awk -F':' '{print $2 "," $1}' ../data/task.txt`
echo "datB="$datB
foreach access ($datA)
echo "access=>"$access
set t_datA = `echo ${access} | awk -F',' '{print $2}'`
echo "t_datA:"$t_datA
    foreach task ( $datB )
        set t_datB = `echo ${task} | awk -F',' '{print $1}'`
        set t_datC = `echo ${task} | awk -F',' '{print $2}'`
        echo "t_datB=>"$t_datB
        if ( $t_datA == $t_datB) then
            echo $access','$t_datC >> ../data/out.txt
        endif   
    end

end
```