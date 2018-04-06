## Navigation Mode

Default mode when starting the client.  

### Keys

<dl>
  <dt>F1</dt>
  <dd>bring up the BigDataViewer help window</dd>
 
  <dt>C</dt>
  <dd>increase color stream seed (change colors)</dd>

  <dt>shift C</dt>
  <dd>decrease color stream seed (change colors)</dd>

  <dt>E</dt>
  <dd>export recorded fix list</dd>

  <dt>U</dt>
  <dd>assign fragment to INVALID list (confirm, used for marking fragments as processed)</dd>

  <dt>J</dt>
  <dd>toggle hiding of fragments in the INVALID list</dd>

  <dt>N</dt>
  <dd>select an unused ID</dd>

  <dt>control S</dt>
  <dd>save painted fragments, assignment table, and ID counter</dd>

  <dt>control shift S</dt>
  <dd>save flattened labels (assigned fragments and painted fragments mapped into voxels)</dd>

  <dt>shift T</dt>
  <dd>switch to intersection fill mode, leave with <b>escape</b> or by <b>click shift button 1</b> to fill the intersection of painted cylinder and flattened labels</dd>

<dt>control C</dt>
<dd>change comment</dd>

<dt>S</dt>
<dd>save annotations</dd>

<dt>A</dt>
<dd>show annotations list</dd>

<dt>G</dt>
<dd>goto annotation</dd>

<dt>O</dt>
<dd>toggle overlay visibility</dd>

<dt>DELETE</dt>
<dd>remove annotation</dd>

</dl>

### Mouse

<dl>
  <dt>click button 1 (left)</dt>
  <dd>select fragment id</dd>

  <dt>click shift button 1 (left)</dt>
  <dd>merge segments (record need merge)</dd>

  <dt>click shift button 3 (right)</dt>
  <dd>detach fragment (record need split)</dd>

  <dt>click SPACE shift button 1 (left)</dt>
  <dd>record need paint</dd>

  <dt>click SPACE shift button 3 (right)</dt>
  <dd>record need general action</dd>

  <dt>click M button 1 (left)</dt>
  <dd>fill flattened segment (assigned fragments and painted labels)</dd>

  <dt>click shift M button 1 (left)</dt>
  <dd>2D fill flattened segment (assigned fragments and painted labels) in the currently visible 2D slice</dd>

  <dt>click SPACE button 1 (left)</dt>
  <dd>fill a circle region in the xy-plane (ad-hoc hack for non-isotropic TEM data, can be a sphere or may change to circle in the currently visible 2D slice)</dd>

  <dt>click SPACE button 3 (right)</dt>
  <dd>erase previously painted labels, getting back to 'background' labels, in a circle region in the xy-plane (ad-hoc hack for non-isotropic TEM data, can be a sphere or may change to curcle in the currently visible 2D slice)</dd>

  <dt>drag SPACE button 1 (left)</dt>
  <dd>fill a circle region stroke in the xy-plane (ad-hoc hack for non-isotropic TEM data, can be a sphere or may change to circle in the currently visible 2D slice)</dd>

  <dt>drag SPACE button 3 (right)</dt>
  <dd>erase previously painted labels, getting back to 'background' labels, in a circle region stroke in the xy-plane (ad-hoc hack for non-isotropic TEM data, can be a sphere or may change to circle in the currently visible 2D slice)</dd>

<dt>click control button 1 (left)</dt>
<dd>select annotation</dd>

<dt>drag control button 1 (left)</dt>
<dd>move annotation</dd>

<dt>click control shift button 1 (left)</dt>
<dd>add presynaptic site annotation</dd>

<dt>control shift button 3 (right)</dt>
<dd>add postsynaptic site annotation</dd>

<dt>control shift button 2 (middle)</dt>
<dd>add synapse annotation</dd>

</dl>

## Intersection Fill Mode

Enables to draw a 2D shape and fill the 3D intersection of this shape and the current label map.  This is useful for splitting falsely merged regions.

### Keys
<dl>
  <dt>ESCC</dt>
  <dd>leave intersection fill mode back to navigation mode</dd>

</dl>

### Mouse

<dl>
  <dt>click shift button 1 (left)</dt>
  <dd>fill intersection of a projection of the painted 2D region and the flattened segment (assigned fragments and painted labels), then leave intersection fill mode back to navigation mode</dd>

</dl>