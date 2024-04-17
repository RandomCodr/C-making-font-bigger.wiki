using System;
using System.Drawing;
using System.Windows.Forms;

namespace FontEnlarger
{
    public partial class MainForm : Form
    {
        public MainForm()
        {
            InitializeComponent();
        }

        private void EnlargeFontButton_Click(object sender, EventArgs e)
        {
            // Define the factor by which you want to enlarge the font
            float enlargementFactor = 1.2f; // You can adjust this value as needed

            // Iterate through all controls on the form
            foreach (Control control in Controls)
            {
                // Check if the control is a Label
                if (control is Label)
                {
                    // Enlarge the font of the label
                    Label label = (Label)control;
                    label.Font = new Font(label.Font.FontFamily, label.Font.Size * enlargementFactor, label.Font.Style);
                }
            }
        }
    }
}