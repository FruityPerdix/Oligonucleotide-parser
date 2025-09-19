# Oligonucleotide Builder

A Python tool for building oligonucleotide molecular structures from sequence notation using RDKit.

## Features

- Parse oligonucleotide sequences with custom notation
- Support for various sugar modifications (deoxyribose, ribose, 2'-fluoro, LNA, 2'-methoxy)
- Multiple backbone types (phosphate, phosphorothioate)
- 5' and 3' end modifications
- Generate molecular properties (MW, exact mass, molecular formula)
- Visualize structures with RDKit

## Requirements

- Python 3.x
- RDKit
- pandas

## Usage

```python
from oligonucleotide_builder import OligonucleotideBuilder

# Define your sequence
sequence = {
    "sequence": "CCATCT",
    "global_sugar": "r",
    "global_backbone": "p",
    "five_prime_modification": "OH",
    "three_prime_modification": "OH"
}

# Build the molecule
builder = OligonucleotideBuilder(dictionary_structures)
parsed_seq, mol = builder.mol_from_sequence(sequence)
```

## Notation

- **Bases**: A, T, C, G, U, I
- **Sugars**: d (deoxy), r (ribose), f (2'-fluoro), l (LNA), m (2'-methoxy)
- **Backbones**: p (phosphate), * (phosphorothioate)

## License

MIT License - see LICENSE file for details.
