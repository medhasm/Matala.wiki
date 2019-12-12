Math:
 * void multiply(Monom m) // multiply this Polygon by Monom m
 *  void add(Polygon p) // add p to this Polynon
 *  void subtract(Polygon p) // subtract p from this Polygon
 *  void multiply(Polygon p) // multiply this Polygon by p

 Utils
 *  isZero():check if this polynom is zero.
 *  Polynom derivative():  returns a new Polygon of the derivative ("NIGZERET").
 *  double f(x) : return this Polygon value at p(x) 
 * boolean equals(Polygon p):  returns true iff for any x: this.f(x) == p.f(x)
 * double root(double x0, double x1, double eps): assuming (f(x0)*f(x1)<=0, returns f(x2) such tha
 1. x0<=x2<=x2  
 2. f(x2)<eps
 *  String toString(): returns a String such that it can be used for init an equal(s) Polygon


