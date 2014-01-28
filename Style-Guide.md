In general the following formats will be used when wrapping the Gtk+ libraries.

A quick note about version numbers:
---------------------------
* In order to quickly tell which version of GTK+ the CoreGTK release targets the versioning scheme includes the wrapped GTK+ version number.
* For example if the currently supported GTK+ version is 2.24 then the first release of CoreGTK targetting that will be 2.24.0 and the second will be 2.24.1 and so on.

Always prefer Objective-C Foundation types:
---------------------------
* Given a Gtk+ function that takes a gint as a parameter the wrapped version should replace the gint with an NSNumber instead.
* Most g-types can be handled this way. For example gchar maps to NSString, gboolean maps to BOOL, gdouble maps to NSNumber, etc.

Convert Gtk+ new functions to Objective-C init methods:
---------------------------
* For example:
  * gtk_dialog_new() would become -(id)init 
  * gtk_file_chooser_button_new(const gchar *title, GtkFileChooserAction action) would become -(id)initWithTitle:(NSString *)title andAction:(GtkFileChooserAction)action

CoreGTK is meant to be a very thin wrapper:
---------------------------
* Rather than convert the Gtk+ properties to Objective-C properties, the Objective-C wrapped should simply implementation the original setters and getters

Misc:
---------------------------
* We use tabs not spaces