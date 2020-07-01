## Data Input

Ideally, data input for gas-condensate material balance should look like the following.

![image](https://user-images.githubusercontent.com/51282928/86150714-f5317800-bb27-11ea-9932-6b7c3e5cc64e.png)

The above data has dewpoint pressure `Pd` of 3430 psia. At pressure above dewpoint `p > Pd`, values of `Rs` and `Bo` are undefined `NaN`. This is normal, because there is no liquid phase.

We can replace these `NaN` values using the theoretical calculation for `Rs` and `Bo`

* <img src="https://render.githubusercontent.com/render/math?math=R_s=\frac{1}{R_{vi}}">

* <img src="https://render.githubusercontent.com/render/math?math=B_o=B_g R_s">