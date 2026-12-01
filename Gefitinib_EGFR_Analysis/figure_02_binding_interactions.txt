#Figure 02: Gefitinib EGFR Binding Pocket and Interactions
#PDB : 2ITY
#Ligand: IRE (Gefitinib)

#Load Structure
fetch 2ity

#Display Protein
hide everything, 2ity
show cartoon, 2ity and polymer.protein
color slate, 2ity and polymer.protein

#Colour Structural regions
Color gray70, 2ity and polymer.protein and (rest 696-711 or rest 980-1022)
color teal, 2ity and polymer.protein and resi 712-762
color tv_orange, 2ity and polymer.protein and resi 763-979

#Display Gefitinib
show sticks, 2ity and resn IRE
color yellow, 2ity and resn IRE

#Frame the protein
zoom 2ity and polymer.protein, 5

#Display residues within 4 Angstrom of Gefitinib
show sticks, byres (2ity and polymer.protein within 4 of (2ity and resn IRE))
color salmon, byres (2ity and polymer.protein within 4 of (2ity and resn IRE))

#Label the four residues identified in the original session
label (2ity and polymer.protein and name CA and resi 719+792+793+796), "%s%s" % (resn, resi)
set label_size, 16
set label_color, black

#Select Met793
select met793, 2ity and chain A and resi 793

#Add computationally generated hydrogen atoms
h_add 2ity

#Refresh Met793 selection after adding hydrogens
select met793, 2ity and chain A and resi 793

#Identify the backbone hydrogen attached to Met793 nitrogen
select met793_NH, (met793 and elem H) within 1.3 of (met793 and name N)

#Measure Met793 backbone nitrogen to Gefitinib N3
distance met793_N_to_N3, (met793 and name N), (2ity and resn IRE and name N3)

#Style the measured distance
set dash_color, magenta, met793_N_to_N3
set dash_width, 3, met793_N_to_N3

#Highlight the two atoms involved
show spheres, (met793 and name N) or (2ity and resn IRE and name N3)
set sphere_scale, 0.25
color red, (met793 and name N) or (2ity and resn IRE and name N3)

#Save the PyMOL session and Figure 2
save /Users/dewminirajapaksha/Desktop/Gefitinib_EGFR_Analysis.pse
png /Users/dewminirajapaksha/Desktop/Figure_02_Gefitinib_EGFR_Binding_Pocket.png, 2400, 1800, 300, ray=1

