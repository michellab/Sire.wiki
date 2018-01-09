Please use this page to identify the features or bugfixes that you are currently developing (where a bugfix is, e.g. a large piece of work needed to address a current problem with Sire). Please give an indication as to which of the next four Sire releases you plan to merge this feature. Note that we will use the below to populate the "CHANGELOG" in Sire, and to provide some release notes to explain for users to understand what has changed in each release.

# 2018.1 Plans - pull request closes 23 March 2018

## Finish gromacs GroTop parser (writing) - Owner: chryswoods
Need to finish the GroTop parser. Currently can only read files. Need to add writing.

## INFRASTRUCTURE: Making Sire into a fully fledged Anaconda package - Owner: chryswoods
The port into Anaconda needs completing, so that "conda install sire" will work with any conda install.

## FEATURE: Easier editing and creation of molecules in Python - Owner: chryswoods
The CutGroup is a necessary part of the machinery in Sire to optimise MC moves, but it gets in the way of users when they are creating molecules from scratch in Python. Atoms have to be added to CutGroups, and have to be added to Residues, meaning that a CutGroup has to be made first. Instead, I want to change it so that CutGroups are as hidden as possible from users, and that atoms will automatically add to the last-created CutGroup and last-created Residue when they are created (and will auto-create a CutGroup and Residue if none currently exist). This will support Python code like;

```python
from Sire.Mol import *
from Sire.Maths import *
from Sire.MM import *
from Sire.Units import *

sodium = Atom("Sodium").edit() \
            .setProperty("coordinates", Vector(0,0,0)) \
            .setProperty("charge", +1*mod_electron) \
            .setProperty("LJ", LJParameter(2*angstrom, 0.15*kcal_per_mol)).commit()

chloride = Atom("Chloride").edit() \
            .setProperty("coordinates", Vector(2,0,0)) \
            .setProperty("charge", -1*mod_electron) \
            .setProperty("LJ", LJParameter(3*angstrom, 0.18*kcal_per_mol)).commit()

ff = InterFF()

for i in range(0,100):
    ff.add( sodium.duplicate().move( 2 * i * Vector(0,1,0) ) )
    ff.add( chloride.duplicate().move( 2 * i * Vector(0,1,0) + Vector(0,1,0) ) )

energy = ff.energy()
```

# Wishlist items not assigned to any person or future release

## WISHLIST: Simulation progress and flushing stdout - Owner: Unclaimed
Sire needs to give out more information about simulation progress, and to also make sure that the stdout is flushed regularly. I would like to create a handle for simulations to report progress via a progress bar (similar to the progress bar used in parts of X-swap). I'd also like to ensure that Sire flushes stdout after every print. The progress bar will be prototyped with the new file parsers, so will be in new_parser branch.

## WISHLIST: Update the Parameter system with types and have checker to find incompatible options - Owner: Unclaimed
The parameter system used for user options doesn't preserve or check type. This needs to be fixed, so that residue names that are numbers are parsed as strings, and so that, e.g. lengths are not passed in when masses are requested. Also, the Parameter system needs to have a concept of valid combinations of inputs, and also mistyped options, so that the config for a simulation can be validated before run (when it may be too late)

## WISHLIST: Better handling on bonding in molecules, and calculation of formal charges - Owner: Unclaimed
There is a need to be able to calculate formal charges on atoms. Heuristics need to be developed. To help, it must be easier to query the bonding within a molecule. I am proposing to create a query interface, called AtomBonding, e.g.

```
AtomBonding a = atom.bonding(map)
AtomBondingSet bonded = a.bondedAtoms();
AtomBondingSet carbons = a.bondedAtoms( Element("C") );

if (atom.property<Element>() == Element("C") and atom.bonding().nBonded( Element("O") ) == 2)
{
   // this may be a CO2 group
   if (atom.bonding().bondedAtoms( Element("O") ).onlyBondedTo(atom))
   {
       // the oxygens are only bonded to this carbon, so this is a CO2 group
   }
}
```
I'd also like the AtomBonding class to have a query interface so that we can recognise common functional groups, i.e.

```
carboxylates = molecule.bonding().find( "-CO2" );
```

or

```
if (atom.bonding().inRing())
{
    if (atom.bonding().nRings() == 1 and atom.bonding().ringCount() == 6)
    {
        //this is a 6 membered ring
        AtomBondingSet ring = atom.bonding().ring();
        if (ring.allAtomsAre( Element("C")) and ring.allAtomsHaveNBonds(3))
        {
            //this is likely to be an aromatic benzene ring
        }
    }
}
```

## WISHLIST: Improve SireUnits - Owner: Unknown / branch: to be created
The SireUnits are powerful, but can be difficult to use in Python. There are some mathematical operations which work with units, but others which force you to drop to floats. This needs to be better exposed, and also made interoperable with other packages unit systems (i.e. allow seamless interconversion with OpenMM).

# Performance improvements not assigned to any person or future release

## PERFORMANCE: Optimisation of protein moves - Owner: chryswoods / branch: to be created
Protein moves, particularly backbone moves are a bottleneck. Code needs to be profiled and optimised in this area.