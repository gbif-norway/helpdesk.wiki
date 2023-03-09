## Protocol with absence data

GBIF Norway generally doesn't publish absence data in sampling datasets. The reasoning: A scientist has gone out and done a systematic survey, and has noted e.g. 5 presences of species x at these points in time/space, and 20 absences at these points in time/space. However: 

1) An absence point is dependent on sampling effort and should really only be considered within the scope of the study and therefore shouldn't be presented in an amalgamated form as GBIF does. 

2) Absence points are displayed in a misleading way on the GBIF map interface as noted in https://github.com/gbif/portal-feedback/issues/1851. 

3) Absences can be derived anyway if you have a list of species that the scientist was looking for in the study included in the metadata. 

Occasionally we do publish absence data, if the person who collected the data is certain that it is a true absence, and there is a reason to do it such as reviewers of a data paper would like to see absences. 