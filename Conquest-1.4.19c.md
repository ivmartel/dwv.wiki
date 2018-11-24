Hi,

I am providing integration of dwv in the latest version of conquest (using newweb). The new mechanism allows series and study level viewing in one source file (dwvviewer_starter.lua). With minimal changes, the dwv-simplistic script works for series if renamed to dwvviewer_starter.lua, changing the urlRoot line as follows:

local urlRoot = 'http://'..server_name..script_name

But I wondered if this a simple app with dwv that allows viewing at study level.

regards,

Marcel