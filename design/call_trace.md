contains(&[7,12,3], 3) => 
(check for empty list) = false => 
(check if 7=3) = false => 
(check if 12=3) = false => 
(check if 3=3) = true => 
return true



 contains(&[7,12,3], 5) => 
(check for empty list) = false => 
(check if 7=5) = false => 
(check if 12=5) = false => 
(check if 3=5) = false => 
return false



all_distinct(&[4, 9, 4]) =>
run contains(&[9, 4], 4) => true =>
return false

all_distinct(&[1, 2, 3]) =>
run contains(&[2,3], 1) => false =>
run contains(&[3], 2) => false =>
return true
