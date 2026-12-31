Gripper Program



# Cup_Grip



## **0 : grip**

input -> DI : 10, Output -> PG2-0 Width 40mm, 15N, DO





## **grip**

##### **#0: Grasp**

    - input -> di : 10 & rg2-0 width >= 40mm, output -> rg2-0

    - width 80mm, 15n, do : 10

****

##### **#1 release**

    - input -> di : 01 & rg2-0 width <=40mm, output -> rg2-0

    - width 100mm, 15n, do : 10



bit : 0/1, 2가지, off / on



**00 : release**

**01 : cup grasp**

**02 : block grasp**

**03 : board marker grasp**

        - input -> width 



###### **grip_all**



    ~~ : tild

    ` : back tic

    @ :

    > :

    < : 

    

    / : 
