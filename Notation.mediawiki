= Notation =

In general:
* Upper case letters like <math>X</math> are arrays (except array dimensions <math>M</math>, <math>N</math>, <math>O</math>)
* Lower case letters like <math>m</math> or <math>i</math> are a scalars
* The parameters to learn will be Greek letters like <math>\alpha</math> or <math>\beta</math>, which will normally also be an array.
* Letters <math>X</math> and <math>Y</math> will be reserved for inputs and outputs respectively.
* Letters <math>M</math>, <math>N</math> and <math>O</math> will be reserved for our arrays' dimensions (as explained below).
* Letters <math>m</math>, <math>n</math> and <math>o</math> will refer to a specific ''row'' or ''column'' of our arrays.
* Letters <math>i</math> and <math>j</math> will be used for other indices.

Input data will be <math>X</math>, which is a 2D array with:
* <math>M</math> ''rows'' (which express the number of ``examples``, scalar)
* <math>N</math> ''columns'' (which is the number of observed ''dimensions'', also scalar)

Output data will be <math>Y</math>, which is another 2D array with:
* <math>M</math> ''rows'' (which express the number of ``examples``, same as <math>X</math>)
* <math>O</math> ''columns'' (which is the number of desired ''outputs'' per ''example'', scalar)

Our ''model'' will consist of a learned function <math>f(\cdot)</math> that will eat ''examples''  <math>X</math> and return predicted outputs <math>\widehat{Y}</math>, differentiating them from the real outputs <math>Y</math>:

<math>\widehat{Y} = f(X)</math>

If necessary, we can specify what we give our model to eat:
* <math>X^{train}</math> for the ''training set'',
* <math>X^{test}</math> for the ''test set'', or
* <math>X^{unseen}</math> for any unseen ''example'' that is not contained in either the ''training'' or the ''testing'' sets.
Their dimension will also have the corresponding ''train'', ''test'' or ''unseen'' superindices, like <math>M^{train}</math>. However, <math>X_m</math> will refer to a general-case ''1-rowed'' example, where it is not specified which set it came from.

We will express by <math>(X|Y)</math> the matrix built with both <math>X</math> and <math>Y</math> next to each other, resulting in a matrix of <math>M</math> ''rows'' and <math>N+O</math> ''columns''.

An array <math>X</math> can also be expressed as <math>X ^{\mathbb{R}(M,N)}</math>, since it is a 2D <math>M</math> by <math>N</math> array, which will be useful for describing multi-dimensional arrays.

If we want to refer to a specific element of an array:
* <math>X_{m,n}</math> refers to the <math>m^{th}</math> ''row'' and <math>n^{th}</math> ''column'' of <math>X</math>.
* <math>X_m</math> will refer to the <math>m^{th}</math> ''row'' of <math>X</math>,
* whereas <math>X_n</math> will refer to the <math>n^{th}</math> ''column''.

Indices like <math>m</math> can take values from with 1 to their capital letter, for example, <math>m = {1:M}</math>.

Expressions like <math>X_{m_1:m_2}</math> will select the sub-matrix delimited by ''rows'' <math>m_1</math> and <math>m_2</math>, both included.
