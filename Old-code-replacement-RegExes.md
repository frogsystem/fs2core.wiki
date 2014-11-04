PHP Regex:

$admin_phrases:
Suche: \$admin_phrases\[[-_a-zA-Z0-9]+\]\[([-_a-zA-Z0-9]+)\]

Suche: \$admin_phrases\[('|")[-_a-zA-Z0-9]+('|")\]\[('|")([-_a-zA-Z0-9]+)('|")\]
Ersetzung: $FD->text("page", "\4")

Suche: \$admin_phrases\[('|")common('|")\]\[('|")([-_a-zA-Z0-9]+)('|")\]
Ersetzung: $FD->text("admin", "\4")


$admin_phrases[template]:
Suche: \$admin_phrases\[template]\[([-_a-zA-Z0-9]+)\]\[([-_a-zA-Z0-9]+)\]
Suche: \$admin_phrases\[('|")template('|")\]\[('|")([-_a-zA-Z0-9]+)('|")\]\[('|")([-_a-zA-Z0-9]+)('|")\]
Ersetzung: $FD->text("template", "\1_\2")
Ersetzung: $FD->text("template", "\4_\7")

$TEXT: 
Suche: \$TEXT\[('|")([-_a-zA-Z0-9]+)('|")\]->get\(('|")([-_a-zA-Z0-9]+)('|")\)
Ersetzung: $FD->text("\2", "\5")

Undefinded Constants:
Suche: \$([a-zA-Z0-9_]+?)\[([-a-zA-Z_]{1}[-a-zA-Z0-9_]*?)\]
Ersetzung: $\1\['\2']