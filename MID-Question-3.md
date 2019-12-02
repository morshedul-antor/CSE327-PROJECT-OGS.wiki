#<?php
/**
 * [OddPrimeCheck function for checking odd and prime number]
 * @param [is_integer] $Num [local variable]
 */
function OddPrimeCheck ($Num)
{
      $flag = true;
/**
 * [checking Num is 2 or not]
 * @var [is_integer]
 */
  if($Num == 2)
     return false;
/**
 * [loop will run untill Num/2]
 * @var [is_integer]
 */
    for($i=2; $i<=$Num/2; $i++)
    {
       if($Num% $i==0)// checking remainder is 0 or not
       return false;
    }

   return flag;
}
?>