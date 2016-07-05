#Buildings
Every Building has a range of open slots, which can be connected to each other.
If 2 or more Slots are connected depending on the slot type the output of the first slot is moved to the second slot.
Every Slot has a small internal storage which can hold some amount of batches if the followup slots can't handle it properly.
If a product passes a Slot it can be changed into a different product or stay the same and have modified properties.
A slot therefore is a single stage in a production process.

Following 4 Slots can be arranged to produce Jam.
As this production queue uses a Quality Check in order to increase the quality of a product and a labelling slot which assigns the make to a product, the result will be a high quality make product. In the end the product is stored and shipped on demand.
|Import Oranges| -> |Jam Machinery| -> |QualityCheck| -> |Botteling| -> |Labeling| -> |Storage|

The same Jam can be produced very pricy but does not have any make on it, and is immediately shipped into stores or dropped if there is no space in the stores left by just doing:
|Import Oranges| -> |Jam Machinery| -> |Botteling| 

As it uses 1/2 o the Slots in the factory it would be possible to produce double the ammount of jam in this building.

# Resource/Raw Material Generation
Resources Buildings create Resources on their slots. For example a Slot where rice is Farmed.
Only very little post processing can be done in a resource building.

# Production Chains