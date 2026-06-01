// P3b
function getRemark(grade) {
    switch (grade) {
        case 'A':
            return 'Excellent performance!';
        case 'B':
            return 'Great job, solid understanding.';
        case 'C':
            return 'Good effort, but room for improvement.';
        case 'D':
            return 'Barely passed. Consider reviewing the material.';
        case 'F':
            return 'Failed. Tutoring is highly recommended.';
        default:
            return 'N/A';
    }
}

// P1
class Student {
    // P1a
    constructor(name, scores) {
        this.name = name;
        this.scores = scores;
    }

    // P1b
    get average() {
        if (this.scores.length === 0) return 0;
        let sum = 0;
        for (let i = 0; i < this.scores.length; i++) {
            sum += this.scores[i];
        }
        return sum / this.scores.length;
    }

    // P1c
    get letterGrade() {
        const avg = this.average;
        if (avg >= 90) return 'A';
        if (avg >= 80) return 'B';
        if (avg >= 70) return 'C';
        if (avg >= 60) return 'D';
        return 'F';
    }

    // P1d
    summary() {
        if (this.scores.length === 0) return { highest: null, lowest: null };
        
        let highest = this.scores[0];
        let lowest = this.scores[0];

        for (let i = 1; i < this.scores.length; i++) {
            if (this.scores[i] > highest) {
                highest = this.scores[i];
            }
            if (this.scores[i] < lowest) {
                lowest = this.scores[i];
            }
        }

        return { highest, lowest };
    }
}


// P2a
const studentName = process.argv[2];
const stringScores = process.argv.slice(3);
const numericScores = [];
for (let i = 0; i < stringScores.length; i++) {
    numericScores.push(Number(stringScores[i]));
}

// P2b
if (!studentName || numericScores.length < 3) {
    console.error(`Error: You must provide a student name and at least 3 scores.`);
    console.error(`Usage: node report.js <Name> <Score1> <Score2> <Score3> ...`);
    process.exit(1);
}

if (numericScores.some(isNaN)) {
    console.error(`Error: All scores must be valid numbers.`);
    process.exit(1);
}


const student = new Student(studentName, numericScores);

const avg = student.average;
const grade = student.letterGrade;
const { highest, lowest } = student.summary();

// P3c
const [score1, score2, ...remaining] = student.scores;

// P3b
const status = avg >= 60 ? 'PASS' : 'FAIL';
const remark = getRemark(grade);

// P3a
const reportCard = `
REPORT CARD: ${student.name}

All Scores:    ${student.scores.join(', ')}

Score Breakdown:
Score 1:       ${score1}
Score 2:       ${score2}
Remaining:     ${remaining.length > 0 ? remaining.join(', ') : 'None'}

Summary:
Highest Score: ${highest}
Lowest Score:  ${lowest}

Final Results:
Average:       ${avg.toFixed(1)}
Letter Grade:  ${grade}
Status:        ${status}
Remark:        ${remark}
`;

console.log(reportCard);
