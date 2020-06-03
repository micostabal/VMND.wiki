The Neighborhoods file format must have the following structure (and be a .txt file).
<br>
First Line: (string) Name of the neighborhood, without spaces.
<br>
Second Line: (integer) Lowest neighborhood number (number denoted as nl).
<br>
Third Line: (integer) Highest neighborhood number (number denoted as nh).
<br>
The following lines describe the i-th (from i = nl, ..., nh) neighborhood and follow this structure.
<br>
i: (integer) the number of the i-th neighborhood.
<br>
ni: (integer) the number of parametrizations of the i-th neighborhood.
<br>
The following 2 * ni lines follow this structure:
<br>
 * name_i_j: (integer or string) Name or integer describing the j-th parametrization of the i-th neighborhood.
<br>
 * fixed_i_j: (string) Names of the fixed variables separated by a space of the j-th parametrization of the i-th neighborhood.