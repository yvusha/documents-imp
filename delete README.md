S.No.	
1	delete the AKS roles and rolebindings
	"If any issues persist please excute and delete the roles from the cmd
Commands : kubectl delete clusterrole <clusterrole-name>
kubectl delete clusterrolebinding <clusterrolebinding-name>"
	"roles and rolebinding deletion from existing aks

kubectl delete clusterrolebinding tms-role-view

kubectl delete clusterrole tms-sp-role
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        kubectl delete clusterrolebinding proapi-cluster-role-admin-binding

kubectl delete clusterrole proapi-cluster-admin

kubectl delete clusterrolebinding tms-cluster-role-admin-binding

kubectl delete clusterrole tms-cluster-role-admin"
2	Make Artifactory as false
3	Delete the AKS providers.
	"kubectl delete daemonset registry-ca -n kube-system
kubectl delete cm registry-ca-setup-script -n kube-system
kubectl delete secret registry-ca -n kube-system"
4	Delete the Aks and aks out related tf
Note 	"Please make sure befor deleting cluster roles we need to take a back of the role admin file and admin role binding files and once you take the back up of this file update roles and rolebinding names with new one 
"
	backup the files
	kubectl get clusterrole tms-cluster-role-admin -o yaml > tms-cluster-role-admin.yaml
	kubectl get clusterrolebinding tms-cluster-role-admin-binding -o yaml > tms-cluster-role-admin-binding.yaml
	Create new roles 
	kubectl apply -f  tms-cluster-role-admin.yaml
	"kubectl apply -f  tms-cluster-role-admin-binding.yaml

"
