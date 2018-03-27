| Basic parameters  | Possible states | Parameter description |
| ------------- | ------------- | ------------- |
| Space dimension | integer | number of dimensions in image |
| Sample size | array of integers | samples along the space dimensions |
| Imaging depth | scalar value | imaging depth in [cm] |
| space orientation | | |
| space origin | | |
| Spacing | array of scalar values | Values describing the voxel spacing in the different spatial dimensions |
| Transducer type | string literal | Value describes the US transducer type. (e.g. US curved array, US linear array, Fabry Perot) |
| Central frequency | scalar value | |
| Frequency bandwidth | scalar value | |

| Downstream parameters | Possible states | Parameter description |
| ------------- | ------------- | ------------- |
| Beamforming Method | string literal | Value is corresponding to a beamforming method (e.g. DAS, Time reversal, DMAS, ...). if N/A the data is unprocessed raw rf data |
| Laser energy correction | scalar value  |  |
| Time Gain Compensation | Array of integers  | The Time Gain Compensation set by the acquisition device to account for acoustic attenuation. Values relate to the signal increase at a specific depth in dB |
