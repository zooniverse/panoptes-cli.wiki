Command to update metadata:

from panoptes_client import Panoptes, SubjectSet

Panoptes.connect()

subject_set = SubjectSet.find(17452)

for subject in subject_set.subjects:
    new_metadata = {}
    for key, value in subject.metadata.items():
        if key[0] == '#':
            new_metadata[key] = value
        else:
            new_metadata['#{0}'.format(key)] = value
    subject.metadata = new_metadata
    subject.save()


Command to link subjects to a new subject set:

cat subjects2link.csv | xargs panoptes subject-set add-subjects 15193