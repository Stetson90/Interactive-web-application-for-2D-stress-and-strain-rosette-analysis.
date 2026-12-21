# Interactive-web-application-for-2D-stress-and-strain-rosette-analysis.
Equations
Stress. σavg=(σx+σy)/2, R=√(((σx−σy)/2)²+τxy²). σ1,2=σavg±R; τmax=R; tan2θp=2τxy/(σx−σy) (use atan2, θp from x-axis to σ1, CCW). θs=θp+45°.
On a plane whose normal is at θ: σn=σavg+((σx−σy)/2)cos2θ+τxy sin2θ; τn=−((σx−σy)/2)sin2θ+τxy cos2θ.

Rosettes. ε(θ)=εx cos²θ+εy sin²θ+γxy sinθ cosθ. Rectangular: εx=ε0, εy=ε90, γxy=2ε45−ε0−ε90. Delta: εx=ε0, εy=[2(ε60+ε120)−ε0]/3, γxy=2(ε60−ε120)/√3. Principal strains: ε1,2=(εx+εy)/2±√(((εx−εy)/2)²+(γxy/2)²), tan2θp=γxy/(εx−εy), γmax=2·radius.

Plane stress Hooke’s law. σx=E/(1−ν²)(εx+νεy), σy=E/(1−ν²)(εy+νεx), τxy=Gγxy, G=E/(2(1+ν)). Principal stresses use ε1,ε2 in the same formulae.

Assumptions & sign conventions
Linear elastic, isotropic, homogeneous; plane stress (σz=0); small strains; gauges perfectly aligned, no transverse-sensitivity correction. Tension positive. τxy positive when it acts in +y on the +x face. Angles positive counter-clockwise. Mohr’s circle plots τ positive downward so that a CCW element rotation θ is a CCW circle rotation 2θ. Gauge angles are CCW from x.

Validation method
Four scenarios (two stress, one per rosette) are hand-calculated in the Validation tab; each expected value was derived independently with the equations above and compared to the app’s live output using a small tolerance for rounding. Example (Q5): σavg=−25, R=√(20²+20²)=28.284, so σ1=3.284, σ2=−53.284, θp=22.5°; at 70°, σθ=−25−15.32+12.86=−27.46 MN/m². Use “Load into calculator” on any case to see its Mohr’s circle and element. Loads: bar σ=σ1, M=σ·Z with Z=t·b²/6 (bending in the plate’s plane, assumed); shaft M=σx·πd³/32 and T=|τxy|·πd³/16 (solid circular section). Steel E=200 GPa, ν=0.3 where the question gives none. Plane angles from the figures are read as the normal’s angle CCW from x; the values σθ and τθ are identical if the opposite normal is used.
