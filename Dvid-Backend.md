# DVID

BIGCAT accesses and stores data through the [DVID](https://github.com/janelia-flyem/dvid) api. To allow for an  easy access to the DVID interface, BIGCAT offers representations of DVID servers, repositories, nodes and data sets as well as loaders and writers. Note that in the current version of DVID, there is no labels64 data type. The last commit offering this data type is [janelia-flyem/dvid@0cd8c9d5](https://github.com/janelia-flyem/dvid/commit/0cd8c9d579a36fd7cb683c4f38f93ec9cbfb672b).

## Creating a new DVID instance

Follow the installation instructions on the [DVID wiki](https://github.com/janelia-flyem/dvid/wiki/Installation).

## Minimal example for using cached labels at multiple resolutions

This example has been tested on [hanslovsky/bigcat@d25bbc](https://github.com/hanslovsky/bigcat/commit/d25bbcf88106ffba8b5d28a6f729a7bbdb4d4e0e)

Necessary imports:
```java
import java.io.IOException;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.HashMap;
import java.util.Map;

import javax.xml.ws.http.HTTPException;

import com.google.gson.JsonIOException;
import com.google.gson.JsonSyntaxException;

import bdv.BigDataViewer;
import bdv.bigcat.composite.ARGBCompositeAlphaYCbCr;
import bdv.bigcat.composite.Composite;
import bdv.bigcat.composite.CompositeCopy;
import bdv.bigcat.composite.CompositeProjector;
import bdv.bigcat.ui.ARGBConvertedLabelsSource;
import bdv.bigcat.ui.RandomSaturatedARGBStream;
import bdv.img.cache.Cache;
import bdv.img.dvid.DvidGrayscale8ImageLoader;
import bdv.labels.labelset.DvidLabels64MultisetSetupImageLoader;
import bdv.spimdata.SequenceDescriptionMinimal;
import bdv.spimdata.SpimDataMinimal;
import bdv.tools.brightness.ConverterSetup;
import bdv.tools.brightness.RealARGBColorConverterSetup;
import bdv.util.dvid.DatasetKeyValue;
import bdv.util.dvid.Repository;
import bdv.util.dvid.Server;
import bdv.viewer.DisplayMode;
import bdv.viewer.Source;
import bdv.viewer.SourceAndConverter;
import bdv.viewer.ViewerOptions;
import bdv.viewer.render.AccumulateProjectorFactory;
import mpicbg.spim.data.generic.sequence.BasicViewSetup;
import mpicbg.spim.data.registration.ViewRegistration;
import mpicbg.spim.data.registration.ViewRegistrations;
import mpicbg.spim.data.sequence.TimePoint;
import mpicbg.spim.data.sequence.TimePoints;
import net.imglib2.display.ScaledARGBConverter;
import net.imglib2.realtransform.AffineTransform3D;
import net.imglib2.type.numeric.ARGBType;
import net.imglib2.type.volatiles.VolatileARGBType;
```

Specify lcoations of server, uuids of repositories/nodes and the data set name:
```java
String url = "http://vm570.int.janelia.org:8080";
String apiUrl = url + "/api";
String uuid = "c223287b023544aa9968be56a81fab34";
String raw = "multisets-raw5";
String labels = "multisets-labels5";

String url2 = "http://emrecon100.janelia.priv";
String apiUrl2 = url2 + "/api";
String uuid2 = "2a3fd320aef011e4b0ce18037320227c";
String raw2 = "grayscale";
String labels2 = "bodies";
```

Create repository and data set representations and specify resolutions:
```java
DatasetKeyValue[] stores = new DatasetKeyValue[3];
for ( int i = 0, l = 2; i < stores.length; ++i, l *= 2 )
{
	String name = labels + "-" + l;
	// create data set on dvid server if not present
	try
	{
		stores[ i ] = ( DatasetKeyValue ) repo.createDataset( name, DatasetKeyValue.TYPE );
	}
	catch ( HTTPException e )
	{
		stores[ i ] = new DatasetKeyValue( repo.getRootNode(), name );
	}
}

final double[][] resolutions = new double[][]{
	{ 1, 1, 1 },
	{ 2, 2, 2 },
	{ 4, 4, 4 },
	{ 8, 8, 8 }
};
```

Specify the data sources (grayscale data and multi-resolution labels):
```java
final DvidGrayscale8ImageLoader dvidGrayscale8ImageLoader = new DvidGrayscale8ImageLoader(
	"http://emrecon100.janelia.priv/api",
	"2a3fd320aef011e4b0ce18037320227c",
	"grayscale" );
final DvidLabels64MultisetSetupImageLoader dvidLabelsMultisetImageLoader = new DvidLabels64MultisetSetupImageLoader(
	1,
	"http://emrecon100.janelia.priv/api",
	"2a3fd320aef011e4b0ce18037320227c",
	"bodies",
	resolutions,
	stores );

final CombinedImgLoader imgLoader = new CombinedImgLoader(
	setupIdAndLoader( 0, dvidGrayscale8ImageLoader )
	);
dvidGrayscale8ImageLoader.setCache( imgLoader.cache );
dvidLabelsMultisetImageLoader.setCache( imgLoader.cache );
```

Convert labels into ARGB
```java
final SegmentBodyAssignment assignment = new SegmentBodyAssignment();
final RandomSaturatedARGBStream colorStream = new RandomSaturatedARGBStream( assignment );
colorStream.setAlpha( 0x30 );
final ARGBConvertedLabelsSource convertedLabels =
	new ARGBConvertedLabelsSource(
		2,
		dvidLabelsMultisetImageLoader,
		colorStream );

final ScaledARGBConverter.ARGB converter = new ScaledARGBConverter.ARGB( 0, 255 );
final ScaledARGBConverter.VolatileARGB vconverter = new ScaledARGBConverter.VolatileARGB( 0, 255 );

final SourceAndConverter< VolatileARGBType > vsoc = 
	new SourceAndConverter< VolatileARGBType >( convertedLabels, vconverter );
final SourceAndConverter< ARGBType > soc = 
	new SourceAndConverter< ARGBType >( convertedLabels.nonVolatile(), converter, vsoc );
```

Basic setup:
```java
final TimePoints timepoints = new TimePoints( Arrays.asList( new TimePoint( 0 ) ) );
final Map< Integer, BasicViewSetup > setups = new HashMap< Integer, BasicViewSetup >();
setups.put( 0, new BasicViewSetup( 0, null, null, null ) );
final ViewRegistrations reg = new ViewRegistrations( Arrays.asList(
	new ViewRegistration( 0, 0 ) ) );

final SequenceDescriptionMinimal seq = new SequenceDescriptionMinimal( timepoints, setups, imgLoader, null );
final SpimDataMinimal spimData = new SpimDataMinimal( null, seq, reg );

final ArrayList< ConverterSetup > converterSetups = new ArrayList< ConverterSetup >();
final ArrayList< SourceAndConverter< ? > > sources = new ArrayList< SourceAndConverter< ? > >();

BigDataViewer.initSetups( spimData, converterSetups, sources );

sources.add( soc );
converterSetups.add( new RealARGBColorConverterSetup( 2, converter, vconverter ) );
```

Create composite, so the overlay of raw data and labels looks nice:
```java
final ArrayList< Composite< ARGBType, ARGBType > > composites = new ArrayList< Composite<ARGBType,ARGBType> >();
composites.add( new CompositeCopy< ARGBType >() );
composites.add( new ARGBCompositeAlphaYCbCr() );
final HashMap< Source< ? >, Composite< ARGBType, ARGBType > > sourceCompositesMap = new HashMap< Source< ? >, Composite< ARGBType, ARGBType > >();
sourceCompositesMap.put( sources.get( 0 ).getSpimSource(), composites.get( 0 ) );
sourceCompositesMap.put( sources.get( 1 ).getSpimSource(), composites.get( 1 ) );
final AccumulateProjectorFactory< ARGBType > projectorFactory = new CompositeProjector.CompositeProjectorFactory< ARGBType >( sourceCompositesMap );
```

Create BigDataView object, set inital view and show it:
```java
final Cache cache = imgLoader.getCache();
final String windowTitle = "bigcat";
final BigDataViewer bdv = new BigDataViewer( converterSetups, sources, null, timepoints.size(), cache, windowTitle, null,
	ViewerOptions.options()
	.accumulateProjectorFactory( projectorFactory ) // nicer accumulation of sources
	// .accumulateProjectorFactory( AccumulateProjectorCompositeARGB.factory ) // not so nice accumulation
	.numRenderingThreads( 16 ) );

// set initial view
final AffineTransform3D transform = new AffineTransform3D();
transform.set(
	4.3135842398185575, -1.0275561336713027E-16, 1.1102230246251565E-16, -14207.918453952327,
	-1.141729037412541E-17, 4.313584239818558, 1.0275561336713028E-16, -9482.518144778587,
	1.1102230246251565E-16, -1.141729037412541E-17, 4.313584239818559, -17181.48737890195 );
bdv.getViewer().setCurrentViewerTransform( transform );
bdv.getViewer().setDisplayMode( DisplayMode.FUSED );

bdv.getViewerFrame().setVisible( true );
```

## SuperVoxelMultisetArray storage in DVID key value stores
The [SuperVoxelMultisetArray](https://github.com/saalfeldlab/bigcat/blob/labels/src/main/java/bdv/labels/labelset/VolatileSuperVoxelMultisetArray.java) stores multiple Multisets by index and is generally used to represent blocks of Multisets. It holds private members:
```java
int[] data;
LongMappedAccessData listData;
 ```
`listData`  holds a member `long[] data`. `listData.data` contains for each Multiset `i` within the `SuperVoxelMultisetArray` one integer  (4 bytes) at position specified by `data[i]`  that indicates the size  (`N`) of that Multiset, followed by `N` pairs of label (`long`, 8 bytes) and count (`int`, 4 bytes).

For storage in DVID key-value stores, both the `data` array (first) with the indices and the `listData.data` array (second) holding the actual Multisets gets dumped into DVID at the according key in the specified order. For retrieving a `SuperVoxelMultisetArray` from a DVID store, proceed as follows:
 1. Send appropriate GET request to DVID server and store response in `byte[] bytes`.
 2. Generate `int[] data` of appropriate size (for blocked data, that's the number of elements within the block). This will be the `data` array holding the offsets within `listData.data` Write the first `4*data.length` bytes of `bytes` into `data`.
 3.  Create storeage of the appropiate size and write the remaining bytes in `bytes` into the associated `long[]` array (you can use ByteUtils to access single bytes within a `long[]` array):
```java
byte[] bytes = /* get bytes from DVID */
data = new int[ /* appropriate size */ ];
int offset = 4*data.length;
/* write first offset bytes from bytes into data */
int size = bytes.length - 4*data.length;
listData = LongMappedAccessData.factory.createStorage( size );
for ( int i = 0; i < size; ++i )
	ByteUtils.putByte( bytes[ i + offset ], listData.data, i );
VolatileSuperVoxelMultisetArray result = new VolatileSuperVoxelMultisetArray( data, listData, true );
```
A working example can be found at [DonwscalingVolatileSuperVoxelMultisetArrayLoaderDvid.tryLoadCached](https://github.com/saalfeldlab/bigcat/blob/2328cccab87170085ffccec59ed4af4481fd8f4d/src/main/java/bdv/labels/labelset/DownscalingVolatileSuperVoxelMultisetArrayLoaderDvid.java#L91-L118)