# Siemens to ismrmd conversion
Follow instructions from this page to install ismrmd and siemens_to_ismrmd: https://github.com/ismrmrd/siemens_to_ismrmrd (if necessary add command: `sudo ldconfig`)

Command for conversion of _.dat_ files:
```bash
siemens_to_ismrmrd -f meas_MID00060_FID02675_dwi_acq_multib_38dir_AP_acc9.dat -o meas_MID00060_FID02675_dwi_acq_multib_38dir_AP_acc9.h5
```

# BART
## Install
Follow instructions from this page to install bart: https://github.com/mrirecon/bart/blob/master/README
```bash
sudo apt-get install gcc make libfftw3-dev liblapacke-dev libpng-dev libopenblas-dev gfortran
git clone https://github.com/mrirecon/bart
cd bart
make
. startup.sh
```

## Coil sensitivities
**bart ecalib**: Estimate coil sensitivities using ESPIRiT calibration.
**bart pocsense**: Perform POCSENSE reconstruction.