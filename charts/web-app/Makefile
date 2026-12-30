

all: dry-simple dry dry-go-modules

dep:
	helm dep update

dry:
	helm template -n test test . -f ./values.yaml -f ./test-values.yaml > test-output.yaml || exit 1
	git diff test-output.yaml

dry-simple:
	helm template -n test test . -f ./values.yaml -f ./test-simple-values.yaml > test-simple-output.yaml || exit 1
	git diff test-simple-output.yaml

dry-go-modules:
	helm template -n test test . -f ./values.yaml -f ./test-simple-values.yaml -f ./test-go-modules-values.yaml -s templates/cloudbuild.yaml > test-go-modules-output.yaml || exit 1
	git diff test-go-modules-output.yaml
