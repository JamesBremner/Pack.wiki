## Define Bins

_Example_:  -b 0:ft:1:5x5x5

_Format_:  {id}:{dim_unit}:{quantity}:{size1}x{size2}x{size3}

_id_:  User identification code

_dim_unit_:  The dimensional units.  Recognized are ft, mm, cm and m which are all converted to inches.  If not recognized, no conversion is done - the dimensions are assumed to be inches.  If all your dimension use the same dimensional unit, then enter something unrecognized e.g. -

_quantity_:  Number of these bins available.  -1 indicates an infinite supply

_size{n}_ : The dimensions of the bin

## Define Items

_Example_:  -i 0:ft:0:1:1x1x1

_Format_:  {id}:{dim_unit}:{constraint}:{quantity}:{size1}x{size2}x{size3}