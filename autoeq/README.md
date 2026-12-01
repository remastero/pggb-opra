# AutoEq's index for PGGB's Studio Headphone EQ

The files here list AutoEq's headphone measurements and targets (https://github.com/jaakkopasanen/AutoEq) at one AutoEq
commit: each one's name, its measurer, its path in AutoEq's repository, its size and its SHA-256. They hold no
measurement. PGGB fetches a measurement or a target from AutoEq itself, at that commit, when a user asks for a fit, checks
it against this index, and keeps it on the user's computer.

Each measurement belongs to its measurer, and PGGB names the measurer beside it. AutoEq's MIT licence covers AutoEq's
software, not the measurements. sources.txt lists the measurers PGGB fetches from (every one but Rtings).

- version.json: the commit, and each file's size and SHA-256
- index.json: the measurements and the targets
- sources.txt: the measurers PGGB fetches from
