| Basic Parameter|  Parameter description |
| ------------- |  ------------- |
| Space dimensions |  {2;3;4}; is this a 2D, 3D, or 3D+t recording |
| sizes |  {x, y, z, t}; size of the recording in each of the dimensions listed above |
| endocing | the encoding of the stored data e.g. {raw, gzip} |
| dtype | data type of the stored data e.g. {float..} |
| Pulse to pulse laser energy | List of laser energy values recorded [same size as t]|

Example for enabling arbitrary transducer geometries:

| Transducer Parameter | Parameter description |
| ------------- |  ------------- |
| transducer origin | {x, y, z}; the origin of the transducer in world coordinates |
| transducer type | Description of Transducer Type |
| transducer central frequency |  |
| transducer bandwidth |  |
| transducer elements | {List of transducer element parameters} |
| transducer sampling rate | spacing in the y direction |
| transducer tgc | {list of value:depth pairs}; Time Gain Compensation set by the acquisition device to account for acoustic attenuation. Values relate to the signal increase at a specific depth in dB. |

| Transducer Element Parameter |  Parameter description |
| ------------- |  ------------- |
| transducer element origin | {x, y, z}; the origin of the transducer element, in the transducer's frame of reference |
| transducer element orientation | {x, y, z}; normal vector of the transducer element's direction |
| transducer element size | {x, y, z}; size of the transducer element |

Example for enabling arbitrary illumination geometries:
(should be very similar to how the transducer elements are represented.)

| Illumination Geometry Parameter|  Parameter description |
| ------------- |  ------------- |

| Illuminator Parameter|  Parameter description |
| ------------- |  ------------- |
| Acquisition wavelengths | List of wavelengths corresponding to individual images [same size as t]|
