Sire uses properties to hold information about molecules, forcefields, systems etc.

These properties are indexed by a name. While any name can be used to store a property, a convention is arising that specifies their default names. For atom properties these also connect to default AtomProperty classes (given in parenthesis). The default property names are;

* coordinates : The coordinates of atoms in a molecule (AtomCoords), or the coordinates of any other object
* forcefield : The "MMDetail/FFDetail" object that describes the forcefield used to parameterise a molecule.
* mass : The mass of atoms in a molecule (AtomMasses), or the mass of any other object
* element : The element type of an atom (AtomElements)
* charge_group : The charge group of an atom in a molecule (AtomIntProperty)
* charge : The partial charge of an atom (AtomCharges), or the charge of any other object
* atomtype : The atom type of an atom, e.g. like an Amber atom type (AtomStringProperty).
* connectivity : The connectivity that gives the bonding information of a molecule (Connectivity)
* bond : The bond parameters for all bonds in a molecule (TwoAtomFunctions)
* angle : The angle parameters for all angles in a molecule (ThreeAtomFunctions)
* urey-bradley : The Urey-Bradley parameters in a molecule (TwoAtomFunctions)
* dihedral : The dihedral parameters for all dihedrals in a molecule (FourAtomFunctions)
* improper : The improper parameters for all impropers in a molecule (FourAtomFunctions)
* intrascale : The intramolecular scaling factors for pairs of atoms within a molecule. This is 0 for excluded (bonded) atom pairs, is 1 for included pairs, and may be a different value for 1-4 pairs (CLJNBPairs)
* LJ : The Lennard Jones parameters of an atom (AtomLJs)
* fileformat : Property of a System that records the format of the original file from which the system was read (StringProperty)
* velocity : The velocity of atoms in a molecule (AtomVelocities), or the velocity of any other object
* force : The force on atoms in a molecule (AtomForces), or the force on any other object
* space : The property of a System that describes the space (e.g. Periodic box) - (Space)
* created_from_restart : Flag to say whether or not the system was created from a restart file (BooleanProperty)
* initial_charge / final_charge : The initial and final charges of atoms in a molecule, if they are being perturbed (AtomCharges)
* initial_LJ / final_LJ : The initial and final LJ parameters of atoms in a molecule, if they are being perturbed (AtomLJs)
* time : The time of when a coordinate or velocity was generated (TimeProperty)
* cutting : The type of cutting to use to break up molecules (e.g. residue-based, atom-based or molecule-based cutting)
* occupancy : The occupancy of an atom in a molecule (from a PDB), (AtomFloatProperty)
* beta-factor : The beta factor of an atom in a molecule (from a PDB), (AtomFloatProperty)
* formal-charge : The formal charge of an atom in a molecule (from a PDB), (AtomFloatProperty)
* parameters : Parameters loaded from the original input file. These are not used by the molecule, but can be stored with the molecule to (sometimes) make it easier to go back to the original parameters.
* gb_radii : GB radii of atoms (AtomRadii)
* center : The center of a molecule (VectorProperty) - this is automatically updated as the molecule is moved
* anchors : The atoms that should not move when applying an internal move (AtomSelection)
* weight function : The function used to apportion the weights of a move to each part of the molecule in an internal move (WeightFunction)
* z-matrix : The z-matrix of a molecule (not used much now) (ZMatrix)
* velocity generator : Function that can generate velocities for atoms (VelocityGenerator)
* flexibility : Object that describes the flexibility of a molecule for internal moves (Flexibility)

These "standard" names are used internally. You can change the name used internally by passing in a mapping from the standard name to your desired name. For example, lets imagine you have loaded a molecule called "mol" and wanted to set the coordinates to a property called "cat"


```python
# set some new coordinates to the "cat" property
mol = mol.edit().setProperty("cat", new_coords).commit()

# now move the molecule. You need to tell the code to look for "coordinates"
# at the property called "cat"
mol = mol.move().translate( Vector(1,2,3), {"coordinates":"cat"} ).commit()
```

The map is a simple Python dictionary mapping the standard name for the property to the name you wish to use. You can use this in most functions. For example, to load a molecule putting the coordinates into the "fish" property and the charges into the "puppy" property use;

```python
from Sire.IO import *
from Sire.Mol import *

# load the molecules
s = MoleculeParser.read("file.top", "file.crd", \
        {"coordinates":"fish", "charge":"puppy"})

# print the coordinates and charge of atoms of the first 
# molecule - at the "fish"/"puppy" properties
for atom in s[MolIdx(0)].atoms():
    print("%s : coords = %s, charge = %s" % \ 
      (atom, atom.property("fish"), atom.property("puppy"))
```
