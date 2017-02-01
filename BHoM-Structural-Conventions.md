# 1D-elements

## Coordinate system
The following local coordinate system is adopted for 1D-elements such as beams and cables:

<img src="https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/BHoM%20Wiki/Coordinate%20axis%20bar.PNG" width ="400">

* x-axis along the centre line of the element  
* z-axis as the normal direction of the element  
* y-axis transverse to the normal  

## Section property nomenclature

GrossArea - Area of the section property  
I<sub>y</sub> - Second moment of area, major axis  
I<sub>z</sub> - Second moment of area, minor axis  
Z<sub>y</sub> - Elastic bending capacity, major axis  
Z<sub>z</sub> - Elastic bending capacity, minor axis  
S<sub>y</sub> - Plastic bending capacity, major axis  
S<sub>z</sub> - Plastic bending capacity, minor axis  
R<sub>g,y</sub> - Radius of gyration, major axis  
R<sub>g,z</sub> - Radius of gyration, minor axis  
  
V<sub>z</sub> - Distance centre to top fibre  
V<sub>p,z</sub> - Distance centre to bottom fibre  
V<sub>y</sub> - Distance centre to rightmost fibre  
V<sub>p,y</sub> - Distance centre to leftmost fibre  
A<sub>s,z</sub> - Shear area, major axis  
A<sub>s,y</sub> - Shear area, minor axis  

## Signs of section forces

### Axial force F<sub>x</sub>  
Positive (+) =  Tension  
Negative (-) =  Compression  
  
### Major axis bending moment M<sub>y</sub> and shear force F<sub>z</sub>  
<img src="https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/BHoM%20Wiki/BHoM%20Structual%20conv%20Moment%20and%20shear%20dir.PNG" width="500">  
  
### Minor axis bending moment M<sub>z</sub> and shear force F<sub>y</sub>  
Same sign convention as for major axis.  
  
### Torsional moment M<sub>x</sub>  
Right hand rule applied.  

<img src="https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/BHoM%20Wiki/BHoM%20Structual%20conv%20Torsion.PNG" width="300">  
