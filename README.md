# Xpress Irving

Independent student guide and grade viewer for Irving. Not a district product.

Open the site to enter averages or read an exported HAC classwork table in the browser. Choose another classwork file to compare periods during a visit. Grades shown are snapshots. There is no automatic sync, Xpress password form, server-side importer, or student database. Reloading clears the view. Use the district's own site for official live grades.

The hosting archive contains only static files. Extract site.zip to inspect or serve them. Render's build command is `python3 -m zipfile -e site.zip public` and its publish directory is `public`. No secrets or environment variables are needed.
