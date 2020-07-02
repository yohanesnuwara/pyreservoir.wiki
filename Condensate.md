## Data Input

Table below lists the required inputs for the program to work. 

|Reservoir|`p`|`Bg`|`Bo`|`Np`|`Gp`|`cf`|`cw`|`swi`|`Rs`|`Rv`|`z`|
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
|Above dewpoint|all|1,3,6|||all|6,7|6,7|6,7|||2,7|
|Below dewpoint|all|1,3,6|1,3,6||all|6,7|6,7|6,7|1,3,6|1,3,6|2,7|

The checklist column (✓) means the required input (the program can't run if one of these inputs is unavailable, `NaN`) for all of the plots. The star column (*),  

Required inputs (the blanked columns mean if we have no data on it, program will still run under theoretical assumptions)

Symbols:

✓ : Required<br>
*) : Variables `cf`, `cw`, and `swi` are required only for `plot6` and `plot7`

Ideally, data input for gas-condensate material balance should look like the following.

![image](https://user-images.githubusercontent.com/51282928/86150714-f5317800-bb27-11ea-9932-6b7c3e5cc64e.png)

The above data has dewpoint pressure `Pd` of 3430 psia. At pressure above dewpoint `p > Pd`, values of `Rs` and `Bo` are undefined `NaN`. This is normal, because there is no liquid phase.

We can replace these `NaN` values using the theoretical calculation for `Rs` and `Bo`

* <img src="https://render.githubusercontent.com/render/math?math=R_s=\frac{1}{R_{vi}}">

* <img src="https://render.githubusercontent.com/render/math?math=B_o=B_g R_s">