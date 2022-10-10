Welcome to the Matrix-rotate-by-90degree-leetcode wiki!
You have to first make the transpose of matrix to its upper half triangle

class Solution {
    public void rotate(int[][] matrix) {
         
         //transpose of a matrix to its upper triangle
           
          for(int i=0;i<matrix.length;i++){
               for(int j=i;j<matrix[0].length;j++){
                
                int temp = matrix[i][j];
                matrix[i][j] = matrix[j][i];
                matrix[j][i] = temp; 
          }   
         }

          // now reverse the row element 
            for(int i=0;i<matrix.length;i++){

                int li = 0;
                int ri = matrix[0].length-1;

           while(li<ri){
int temp = matrix[i][li];
matrix[i][li] = matrix[i][ri];
matrix[i][ri] = temp;
               li++;
               ri--;
           }

            }




    }
}