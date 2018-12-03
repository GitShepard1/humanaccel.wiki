This is the QBI Human Exercise Accelerometry page

The QBI Human Exercise Accelerometry package is a wrapper for existing accelerometry processing packages but for parsing a directory of .agd files into an Xnat uploadable (or any database) format. The main output currently is two .csv files - one for the raw data containing all the major details including day, valid_day, mvpa measures, sed time etc and the summarised over the month which averages these values over the week (at least four valid_days). 

The current algorithm works on the following parameters.  