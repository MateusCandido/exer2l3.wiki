public class exer2l3{
	public static void main(String args[]){
	
	double v1,v2,r1,r2;
	
	v1 = Input.readDouble("Digite um valor: ");
	v2 = Input.readDouble("Digite um valor: ");
	r1 = v1;
	r2 = v2;
		
		while(r2 > 0){
			
		r1 = r1 * v1;
			
		r2 = r2 - 2;
		
		}

		System.out.println("A potência de "+v1+"^"+v2+" é de "+r1);

	}
}
