**counter design:**



module up\_counter(



input clk,



input reset,



input mode,



output \[3:0] counter,



output wire clk\_d



);



reg \[3:0] count;



reg \[28:0] div\_cnt;



// Clock Divider



always @(posedge clk or posedge reset)



begin



if (reset)



div\_cnt <= 29'd0;



else



div\_cnt <= div\_cnt + 1'b1;



end



// Generate divided clock



assign clk\_d = div\_cnt\[0];



// Up / Down Counter



always @(posedge clk\_d or posedge reset)



begin



if (reset)



count <= 4'd0;



else if (mode == 1'b1)



count <= count + 4'd1;



else



count <= count - 4'd1;



end



// Output assignment



assign counter = count;



endmodule





**testbench:**



module tb\_counter;



reg clk;



reg reset;



reg mode;



wire \[3:0] counter;



wire clk\_d;



// Instantiate the counter



up\_counter uut (



.clk(clk),



.reset(reset),



.mode(mode),



.counter(counter),



.clk\_d(clk\_d)



);



// Clock generation



initial begin



clk = 1'b0;



forever #10 clk = \~clk;



end



// Monitor output



initial begin



$monitor("Time=%0t | Reset=%b | Mode=%b | Counter=%d | Clock\_D=%b",



$time, reset, mode, counter, clk\_d);



end



// Test sequence



initial begin



// Generate waveform



$dumpfile("counter.vcd");



$dumpvars(0, tb\_counter);



// Initial values



reset = 1'b1;



mode = 1'b1;



\#40;



reset = 1'b0;



// UP counting



$display("----- UP COUNTER -----");



mode = 1'b1;



\#500;



// DOWN counting



$display("----- DOWN COUNTER -----");



mode = 1'b0;



\#500;



// Reset test



$display("----- RESET TEST -----");



reset = 1'b1;



\#40;



reset = 1'b0;



\#100;



$display("----- SIMULATION COMPLETED -----");



$finish;



end



endmodule

